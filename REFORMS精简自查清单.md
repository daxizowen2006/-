# REFORMS 精简自查清单（选题潜力初筛分类器）

> 用途：提交前逐条打勾，回答课堂抽问的三类问题。全部结论以 `report/评测与审计报告.pdf` 与 `data/results/` 中的真实产出为准。

| # | 检查项 | 状态 | 证据位置 |
|---|--------|------|----------|
| R1 | 分析单元明确：1 行 = 1 篇历史作品（唯一 video_id 去重） | [x] | `DATA_CARD.md` / `src/prepare_data.py` |
| R2 | 有效样本量满足单人 ≥300 条（清洗去重后） | [x] | `data/results/summary.json` |
| R3 | 标签来源合法：仅用发布后相对同账号历史中位数倍率 + 稳定观察窗 | [x] | `DATA_CARD.md` / `src/prepare_data.py` |
| R4 | **零目标泄漏**：X 只含预测时刻可得信息；views/likes/comments/dislikes 等一律不入模 | [x] | `DATA_CARD.md` 特征白名单 / `src/evaluate.py` |
| R5 | 历史中位数为严格过去扩展窗口（不含当前及未来视频） | [x] | `src/prepare_data.py` |
| R6 | 防泄漏切分：按发布时间早训近测，开发调试集与最终锁死测试集隔离 | [x] | `src/evaluate.py` |
| R7 | 最终测试集只评估一次，不对其调参/改阈值 | [x] | `README.md` 复现说明 |
| R8 | 三档阶梯对照在同一测试集并列汇报 | [x] | `report/评测与审计报告.pdf` |
| R9 | 混淆矩阵含具体条数，Precision/Recall/Macro-F1 附分子分母或 5 折均值±标准差 | [x] | `data/results/metrics.json` |
| R10 | 阈值结合岗位误判代价在开发集选定并说明 | [x] | `MODEL_CARD.md` |
| R11 | 分组误差审计 ≥1 维度，报告 FPR/FNR 与系统性偏差 | [x] | `data/results/group_audit.csv` |
| R12 | 抽查 ≥20 条误报/漏报归类错因 + 边界清单 | [x] | `data/results/error_cases.csv` |
| R13 | 20 条纯人工 vs 模型辅助盲测，保留原始打分凭证（时间戳） | [ ] | `data/results/blind_test_template.xlsx`（需本人真实填写后留证） |
| R14 | 仓库整洁：无 API Key/Cookie/密码/隐私，无 .venv/node_modules/大权重 | [x] | 见 `README.md` 合规说明 |
| R15 | 一人组在 PR 下记录自我复查与取舍理由 | [ ] | `GitHub协作指引.md` 模板 + GitHub PR 评论（需本人操作） |
| R16 | （进阶加分项一）交互演示与作品集首页 | [x] | `demo/index.html`（真实模型参数驱动，误差 0.0） |

## 三个必答问题的自检答案锚点

1. **指着 DATA_CARD 任一特征列：这一列在预测那一刻真的拿得到吗？**
   → 见 `DATA_CARD.md`「预测时刻可得性」列，逐列标注来源与时间点。
2. **指着 1 个误报或漏报样本：模型当时为什么判错、怎么定位到的？**
   → 见 `data/results/error_cases.csv` 与报告「典型错例」小节。
3. **指着某位同学名下 1 条 PR：为什么这么改、相比初版否决了什么？**
   → 见 GitHub PR 描述与自我复查记录（本人真实操作后填写）。
