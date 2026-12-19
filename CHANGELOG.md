# Changelog

## usage-monitor-plugin-kimi 1.5.0 (2026-12-19)

- 新增任务栏迷你图 `km.mini.groupBars`（MiniGroupBarChart，限额分组柱状图）与 `km.mini.progressBars`（MiniMultiProgressBars，限额多进度条）：5h / 周 / 总用量三组数据切换，与 MiniMax / 智谱同批声明。
- 新增 tokenRefresh 令牌静默续期声明：接口令牌 15 分钟过期、刷新令牌 90 天有效，续期响应轮换双令牌全部写回（宿主 v0.103.0-beta 起支持；旧宿主会静默忽略导致令牌过期后取数失败）。
- 取数改版：GetUsages 接入周窗口与 5h 频限积分三件套（5h 无 used 由 computed subtract 补齐）；ListBalanceActions 按 responseKey 分键存放订阅/加油包两套响应，加油包流水 stopWhenKnownField 翻页并按额度行落表（quota_rows append）；ListUnifiedRequests 恢复不过滤请求类型（成功消耗行枚举不在旧两类内，按已知两类过滤会整批排除）。
- 5h / 周窗口 used_percent 增加常量 0 兜底：窗口存在（有 resetTime）而 ratio 被 protobuf 省略时补 0，避免卡片状态行整段不显示。
- 下线 `km.chart.totalUsedTrend` 卡片图（口径由窗口积分字段家族替代）；摘除三张开发态直方图示例声明（不进发布形态）。
- 登录锚定 URL 从 /membership/subscription 迁至 /settings/subscription。
- minSdkVersion 0.48.0 → 0.103.0：声明使用 tokenRefresh 静默续期，提高宿主版本闸。

## usage-monitor-plugin-kimi 1.4.0 (2026-09-05)

- 移除 meta.iconUrl / meta.iconUrlDark，logo 改为运行时从网页 favicon 抓取（宿主按主题选择可渲染资源）。

## usage-monitor-plugin-kimi 1.3.0 (2026-09-05)

- 新增迷你多圆环图 `km.mini.multiRing`（MiniMultiRingChart）：5h / 周 / 总用量三个百分比同心多圆环，循环切换数据组。
- 修复多圆环图首次启用时数据组默认勾选：未配置时默认全选所有数据组，避免退化为单环。

## usage-monitor-plugin-kimi 1.2.0 (2026-09-05)

- 新增迷你堆叠柱状图 `km.mini.stackedBar`：按 feature(channel) x day 透视 `amountRatio`，产物 `mini_series_group:km.daily.credit_*`。
- `StackedProgress` 改造：Upper 字段由常量基数改为字段派生；`X-1r/X-2r/X-3r(total_amount)` 下线。
- 流水透视剔除无状态码记录（`ListBalanceActions` 的 `httpStatusCode`/`request_status` 为 NULL），只统计真实状态码。
- 下线 X-8 subscription_active 相关 computed 段。

## usage-monitor-plugin-kimi 1.0.0 (2026-09-02)

Initial release as an independent plugin repository.

迁移自主项目 `src/Plugins/UsageMonitor.Provider.`（如适用）。
