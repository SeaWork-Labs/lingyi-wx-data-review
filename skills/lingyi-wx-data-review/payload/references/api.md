# 数据复盘链路 · 服务接口说明

脚本 `scripts/wx_analyze.py` 已封装全部调用，本文档供排障与参数对照用。
本链路全部接口为**同步**调用（无队列）：`parsed → completed` 两态，跳步返回状态冲突类业务码。

- Base URL：`config.json` 的 `BASE_URL`（或环境变量 `WX_ANALYZE_BASE_URL`、`--base-url` 参数）
- 路由前缀：`/api/v1/wechatmp-ops`
- 鉴权头：`Authorization: <api_key>`（裸 key，不带 Bearer）
- User-Agent：`wx-analyze-client/1.0`
- 响应信封：`{api_version, result, code, biz_code, message, timestamp, data}`，`code=200` 且 `biz_code=0` 为成功

## 业务码（biz_code）

8 位整数，结构 `1 SS DDD EEE`：`SS=52` 是本服务编号，`DDD` 是业务大类，`EEE` 是序号。
脚本按 `DDD` 段翻译退出码（公式 `(biz_code - 10000000) // 1000 % 1000`），无需逐个记忆：

| 大类 DDD | 含义 | 典型 biz_code | 脚本退出码 |
|---|---|---|---|
| 001 VALIDATION | 参数/输入校验失败（文件类型非法、归类调整不合规等） | 62001xxx | 2 |
| 002 AUTH | 用户 api_key 校验不通过 | 62002xxx | 3 |
| 005 QUOTA | 账户点数不足 / 配额用尽 | 62005xxx | 4 |
| 003 / 004 等其它 | 任务不存在、状态不允许该步骤（如未归类先要洞察） | 62003xxx / 62004xxx | 按命令语义保底（提交 4 / 其余 5） |
| — | HTTP 401/403 | — | 3 |
| — | HTTP 5xx、网络不可达、请求超时 | — | 6 |
| — | 文件直传对象存储非 2xx（含连接失败/超时） | — | 6 |

## 端点

### 1. 上传表格并同步解析

表格**不再随任务接口以 multipart 上传**：先申请上传票据、按票据把文件直传对象存储、再调确认接口让服务端落库，
最后把拿到的 `upload_id` 随 JSON body 提交给任务接口。四步由 `data-review submit` 一条命令自动完成，
命令行参数与用户可见流程不变。多文件时**逐个文件走完 ①②③ 再处理下一个**，任一文件在任一步失败当场退出并在
stderr 指明是哪个文件的哪一步，不会带着半截上传去建任务。本地预检（文件存在、扩展名为 `.xlsx`/`.csv`、内容非空）
在申请票据**之前**全部做完，任一不合格直接退出码 2，一个请求都不发。

**① 申请上传票据**

`POST /upload-tickets` — `application/json`，带 `Authorization`（裸 key）

```json
{ "filename": "导出1.xlsx", "content_type": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" }
```

- `content_type` 可省；脚本按扩展名给出提示值（`.xlsx` → `…spreadsheetml.sheet`，`.csv` → `text/csv`）
- 响应 `data`：`{upload_id, upload_url, method, content_type, expires_in}`
- 鉴权失败退 3；扩展名不支持等校验类 `biz_code`（62001xxx）按上表翻译退 2

**② 直传对象存储**

按票据的 `method`（`PUT`）把**文件原始字节**发到 `upload_url`，请求头只带 `Content-Type: <票据返回的 content_type>`。

- **这一步的对端是对象存储、不是本服务：绝对不能带 `Authorization`** —— `upload_url` 已自带预签名，
  多一个鉴权头会被 OSS 判为签名冲突直接拒绝
- `Content-Type` 必须与票据返回值逐字一致（签名的一部分），脚本只认票据返回值、不用本地猜测值
- 非 2xx（含连接失败、超时）一律视为上传失败 → **退出码 6**（沿用「网络 / 服务不可用」那一档）；
  此时任务尚未发起，不扣点，重跑整条 `submit` 即可

**③ 确认落库**

`POST /upload-tickets/{upload_id}/confirm` — `application/json`，空 body（`{}`），带 `Authorization`（裸 key）

- 响应 `data`：`{upload_id, asset_id, filename, size, content_type}`
- **确认失败就不提交任务**：服务端只认自己库里的记录，未确认的直传等同没传。
  失败时 stderr 打「上传确认失败（文件名）」并按服务端 `biz_code` 语义退出（默认退 4，鉴权 3 / 校验 2 / 5xx 与网络 6）
- 确认成功后脚本打一行进度：`· 上传 导出1.xlsx (123 KB) → 已确认`

**④ 提交解析任务**

`POST /data-reviews` — `application/json`（不再有 multipart）

```json
{ "uploads": [{"upload_id": "…"}] }
```

- `uploads` 元素**只带 `upload_id`**：不传 `filename`、更不传任何 URL，文件名与对象地址服务端自己有记录
- `uploads` 顺序与用户给出的 `--files` 顺序一致

响应 `data`（同步返回，`status` 为 `parsed`）：

```json
{
  "task_id": "...", "status": "parsed",
  "preview": {
    "column_mapping": [{"source": "总阅读人数", "field": "reads", "method": "keyword"}],
    "files": [{"name": "导出1.xlsx", "row_count": 45}],
    "merged_row_count": 68, "duplicate_conflicts": 2,
    "date_range": {"start": "2026-01-03", "end": "2026-07-28"},
    "unmatched_columns": ["…"], "missing_optional_fields": ["…"],
    "min_viable": true, "missing_required_fields": [],
    "score_match": {"matched_count": 3, "total_count": 68, "matched_titles": ["…"]}
  }
}
```

- 编码探测、sheet/表头定位、模糊列名匹配、多文件按标题+发布时间去重合并全在服务端完成
- `min_viable=false` 时本链路到此为止（客户端话术引导用户核对导出报表类型）
- 解析不扣点；`score_match` 是服务端按（账号, 标题）查库匹配的已有单篇评分产物

### 2. 选题归纳 / 覆盖

`POST /data-reviews/{task_id}/topic-groupings` — 空 body，服务端 LLM 归纳 3–8 类

`PUT  /data-reviews/{task_id}/topic-groupings` — 用户调整后覆盖（服务端校验类目数量与标签引用）：

```json
{
  "topics": [{"key": "industry_take", "label": "行业观点"}],
  "article_tags": [{"title": "…", "topic_key": "industry_take"}]
}
```

- 两者响应 `data` 同构：`{task_id, topics, article_tags}`
- 归纳/覆盖不扣洞察点

### 3. 生成复盘洞察

`POST /data-reviews/{task_id}/insights` — 空 body

响应 `data`（`status` 转 `completed`）——五区块结论：

```json
{
  "task_id": "...", "status": "completed",
  "overview": {"sample_size": 68, "date_range": {…}, "baseline_quality": "full | limited | insufficient"},
  "anomalies": [{"title": "…", "metric": "reads | engagement_rate", "ratio": 2.3, "direction": "high | low", "topic_label": "…"}],
  "high_low": {"skipped": false, "reason": null, "high": [...], "low": [...],
               "matched_dimensions": {…}, "mismatch_points": [...]},
  "topic_performance": [{"label": "…", "count": 6, "avg_reads": 3120, "vs_baseline_ratio": 1.8}],
  "strategy_suggestions": [{"conclusion": "…", "evidence": "…（含数字与来源）", "action": "…"}],
  "points_charged": 30
}
```

- 统计计算（滚动基准/异常/分组/四象限/选题聚合）与策略建议均为服务端产物，客户端逐字引用
- 洞察成功后扣一笔洞察点数；重复调用同一任务的 insights 以服务端幂等策略为准

### 4. 生成 HTML 报告

`POST /data-reviews/{task_id}/reports`

```json
{ "include_html": true }
```

- 响应 `data`：`{task_id, report_html, filename, size_bytes, url, points_charged}`
- 脚本把 `report_html` 写入本地文件（`--out` 可为目录或文件，默认 `./{filename}`），打印 `WX_ANALYZE_REPORT_FILE=<绝对路径>`
- 报告渲染/重跑不扣点

## 调用顺序与超时

- 固定顺序：`submit → groupings（可多次 PUT）→ insights → report`；跳步会收到状态冲突类业务码（退出码 5），按序补调即可
- 本链路无轮询；脚本对 groupings/insights 用较长的单次超时（300 秒）等待同步 LLM 返回
- 上传各步的超时：申请票据 60 秒，直传对象存储 300 秒，确认落库 60 秒
- 网络中断（退出码 6）直接重试同一命令；`task_id` 不变不重复扣点。上传阶段失败时还没有 `task_id`，
  重跑 `submit` 会重新申请票据、重新直传，同样不扣点

## stdout 契约

```
WX_ANALYZE_TASK_ID=<任务 ID>            # submit 成功后
WX_ANALYZE_POINTS_USED=<实际扣点>       # insights / report 后（可能为空）
WX_ANALYZE_REPORT_FILE=<报告绝对路径>   # report 落地后
=== WX_ANALYZE_RESULT_START ===
<结构化结果 JSON（已剥 report_html）>
=== WX_ANALYZE_RESULT_END ===
```

进度信息只走 stderr，stdout 只有标记行与结果块。

## 计费

- 上传票据、文件直传、上传确认、解析（submit）、选题归纳/覆盖（groupings）不扣点
- 洞察（insights）成功后扣一笔洞察点数
- 报告渲染、重试失败的网络请求不扣点
