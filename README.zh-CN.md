# quant-factor-observatory

[English README](README.md)

[打开因子观测站](https://runchengxie.github.io/quant-factor-observatory/)，查看因子定义和数据覆盖范围。读 Alpha 810 的结果时，可以对照单个因子的统计结果和多重检验校正结果。一次检验的因子越多，偶然出现显著结果的机会就越大。

本站读取经过审核的静态快照。因子计算和回测在站外完成，公开的聚合结果不含逐股信号或组合权重。

## 站点入口

- `/`：研究总览与数据上下文
- `/alpha810`：Alpha 810 聚合因子证据目录与详情
- `/factors`：统一因子目录
- `/quality`：历史风险数据质量
- `/jumps`：跳跃风险分解展示
- `/hermite`：分布形状与状态展示
- `/fundamentals`：基本面与人力资本研究目录
- `/studies`：PB/ROE、研发投入与职工薪酬的研究专题和证据边界

## 公开数据边界

公开快照可以包含因子名称、研究族、公开研究定义、经济直觉、研究状态、数据质量、脱敏横截面摘要、时间序列示例、聚合归因、point-in-time 状态、覆盖范围和缺失情况。

公开快照不包含精确计算算子、参数窗口、组合规则、原始数据供应商映射、本地路径、逐股票信号、组合权重、交易执行细节、私有回测代码、原始数据或凭证。

## 本地运行

站点直接消费 `site/public/data/` 中已提交的公开快照：

`factor-snapshot.json` 是演示数据，包含 3 只股票和连续 42 个日历日期，其中包括非交易日。旧字段 `trading_days` 在页面上显示为“示例日期”。基本面 PIT 数据来自独立的 `fundamental-snapshot.json`；两份快照的日期范围、股票池和可用性定义不能混用。

```bash
npm ci --prefix site
npm run dev --prefix site
npm run build --prefix site
```

更新公开快照时，应在私有研究环境中生成脱敏结果。提交前运行：

```bash
python scripts/audit_public_release.py
python -m unittest discover -s tests -v
python scripts/audit_research_updates.py --check
```

以上命令从仓库根目录执行。复核基线检查将已提交的公开投影与记录的基线对比；未指定 `--owner-root` 时，私有来源仍标记为 `not_checked`。检查失败时应先复核证据变化，不能仅为通过检查而重新生成基线。

构建依次执行旧因子证据契约检查、TypeScript 项目检查和 Vite。仓库没有单独配置 lint 命令或覆盖率阈值。`npm audit --prefix site` 单独检查依赖漏洞公告；公开发布审计通过不代表依赖安全检查通过。

浏览器检查使用 Chromium：

```bash
(cd site && npx playwright install chromium)
npm run test:e2e --prefix site
```

每次浏览器测试都会在可用的本地端口启动独立预览服务，并将构建、trace 和测试结果写入系统临时目录（Unix 上为 `TMPDIR`）中的独立 `observatory-playwright-*` 目录。可通过 `PLAYWRIGHT_PORT` 指定端口；端口被占用时会失败，不会复用其他服务。

失败的测试在 `test-results` 中保留 Playwright trace、截图和错误上下文；通过的测试丢弃 trace 和截图。使用 `npx playwright show-trace <path-to-trace.zip>` 查看保留的 trace。CI 以 `browser-failures-<commit>` 上传失败诊断，保留 14 天。临时产物保留供检查，复核后可清理。

浏览器功能测试使用备用字体和外部字体样式表的本地 fixture，验证数据、控件、本地化和布局，不依赖字体 CDN 是否可用，也不验证线上字体服务。语言操作、主题和快照来源标签使用 locale catalog。

Alpha 810 快照由 [`money-trees`](https://github.com/runchengxie/money-trees) 生成。当前 schema 1.2 快照覆盖 2016–2025。除聚合 IC、RankIC、覆盖率、分组收益、年度与沪深 300 市场状态摘要、不确定性估计和全因子多重检验诊断外，还包含 HAC 滞后敏感性和移动区块 bootstrap 区间。快照不包含逐证券值、组合权重或原始数据路径。历史输入的时点可得性和真实成交价尚未证实。公开契约见[英文契约](docs/alpha810-public-contract.md)和[中文参考](docs/alpha810-public-contract.zh-CN.md)，研究专题发布边界见[英文契约](docs/research-publication-contract.md)和[中文说明](docs/research-publication-contract.zh-CN.md)。

网站默认使用 `en-US`，支持 `zh-CN`，在本地存储可用时保留语言选择。未知的已保存 locale 回退到英文。快照校验错误按所选语言呈现，HTTP 状态和 schema 字段名保持原文。切换语言不改变快照数据或校验规则。因子族筛选在 URL 中使用原始目录标识，切换语言后保持不变；旧链接中的英文或中文因子族名称仍可使用。

## 与完整公开研究的关系

本站维护因子目录组织、标准化因子专题、发布状态和符合发布契约的审核投影。独立的市场研究项目及其项目级方法由 [`quant-market-research`](https://github.com/runchengxie/quant-market-research) 维护。符合本站来源身份和审核要求的因子专题可以在此展示；应链接到权威方法与证据，不复制整份源材料。私有策略证据仍由所属仓库维护，只有明确审核并脱敏的投影可以发布到本站。

小盘股与微盘股的持续深入研究、文献交叉核查和跨市场研究，现由 [A Study in Small Caps](https://runchengxie.github.io/a-study-in-small-caps/) 维护。本站现有图表与记录保留为注明日期的历史来源；本次衔接没有重新运行研究。

## 人力资本与职工薪酬研究

目录包含职工薪酬强度、人力资本效率、职工薪酬变化、收入与薪酬背离，以及劳动强度与投资状态等实验性专题。这些条目表达研究假设，不代表已完成 A 股预测验证。公开评估不可用时，页面会明确显示。

## 私有研究与公开发布

```text
私有研究引擎
    ↓ 运行回测、归因和稳健性检查
脱敏公开快照
    ↓ 仅保留公开契约允许的字段
quant-factor-observatory
```

历史提交中可能包含后来移除的内部实现。若需要改变历史可见内容，应在保留备份后创建干净的公开仓库，或经明确授权重写历史。普通删除不会清除 Git 历史、fork 或现有克隆。

研究导航让 `/studies` 聚焦可搜索的专题卡片。每个专题记录证据依据、实验、解释变化和可展开的来源复核记录。`/studies/evidence` 提供跨专题矩阵，`/studies/compare` 保留已登记的定量比较。面向用户显示的复核时间使用所选语言和 Asia/Shanghai 时区；来源详情保留原始时间戳。

## 分布形态与跳跃探索

跳跃页按 IVhat + RLJV + RSJV 比较全部公开观测，支持方差绝对值与占 RV 比例切换、表格排序和单条分解查看。表格保留缺失及无效观测；图表排除负值、分解不一致及 RV 为零的观测。

Hermite 页可选择日期范围，比较同一指标的多只示例股票。序列按日期对齐并保留缺失值；有效数量、中位数、最小值和最大值均从当前展示序列计算，展开表格可查逐日数值。这些统计描述指标值，不代表原始收益分布，也不混用另行发布的截面分位数。演示的 42 个日期包含非交易日。

### 证据复核日期

专题索引和证据摘要显示公开证据记录的复核日期，并与数据快照日期、自动来源检查时间分开。`site/src/evidenceReviewRecords.json` 从现有导航记录和历史风险来源元数据提取这些信息；没有记录的日期保留为 null。更新来源后，运行 `python scripts/build_evidence_review_records.py` 同步元数据。公共契约测试会将日期和来源版本与引用的数据文件核对。
