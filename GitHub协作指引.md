# GitHub 协作留痕操作指引（单人组）

> 作业要求真实提交、真实 Issue 关联、PR 下记录自我复查与取舍理由、答辩后修订 PR。以下模板供你本人复制填写并真实推送；本仓库交付物不含任何伪造的提交或 PR 记录。

## 0. 推送前合规检查
```bash
# 确认不含大体积/违规文件
git status
grep -rniE "api[_-]?key|cookie|password|token" . --exclude-dir=.git
# .gitignore 已排除 data_raw/ wheels/ .venv/ node_modules/ *.zip *.whl
du -sh .   # 应远小于几十 MB
```

## 1. 建议的 Issue（每个对应一块真实工作）
- `#1 数据清洗与零泄漏打标`：说明去重、14 天稳定观察窗、相对倍率 ≥2 打标、X/Y 白名单。
- `#2 防泄漏切分与三档阶梯评测`：时间切分、dev 选阈值、锁死 test 只评一次。
- `#3 分组误差审计与 20 条错例`：账号体量/题材分组、大号系统性漏报、20 条错因归类。
- `#4 20 条盲测凭证与交互演示`：盲测模板与分析脚本、demo 页面。
- `#5 12-31 答辩意见与修订`：课堂记录修改意见后开修订 PR。

## 2. 建议的提交 / PR 拆分（每个 PR 关联一个 Issue，PR 下写自我复查）
| PR | 关联 Issue | 主要改动 | PR 描述里必须写的「自我复查与取舍」 |
|---|---|---|---|
| PR1 数据准备与 DATA_CARD | #1 | `src/prepare_data.py`、`data/analysis_table.csv`、`DATA_CARD.md` | 曾想把 `likes` 放进账号历史特征，自我复查认为会引发"点赞入模"合规争议，否决并只保留 views 构造账号历史，likes 仅留在标签侧 |
| PR2 评测与三档对照 | #2 | `src/evaluate.py`、`src/export_demo.py`、`MODEL_CARD.md` | 曾考虑随机切分，否决（会泄漏未来账号热度）；阈值按 dev 代价 3:1 选，锁死 test 不调参 |
| PR3 审计、错例与盲测 | #3 #4 | `error_cases.csv`、`group_audit.csv`、`blind_test_template.xlsx`、`src/blind_test_analyze.py` | 错因归类标注为启发式、非人工 GT；盲测人工列留空不伪造 |
| PR4 报告、PPT 与作品集演示 | #4 | `report/`、`src/make_report.py`、`demo/`、`答辩抽问速查卡.md` | 如实汇报文本特征未提升 Macro-F1，不挑选有利口径；demo 由真实模型参数驱动 |
| PR5 答辩后修订（12/31 后） | #5 | 按课堂意见修订 | 记录每条课堂意见如何落实、相比初版否决了什么 |

## 3. PR 描述模板（可直接复制）
```
## 关联 Issue
Closes #__

## 本次改动
- ...

## 自我复查与取舍（单人组必填）
- 复查项 1（数据质量/切分/指标/公平性）：...
- 相比初版否决了什么、为什么：...
- 复核证据：python src/evaluate.py 输出 summary.json；DATA_CARD 第 4 节白名单

## 合规确认
- [ ] 无 API Key / Cookie / 密码 / 隐私
- [ ] 无 data_raw / wheels / .venv / 大文件
```

## 4. 答辩后修订时间线
- 12/31 课堂汇报：记下修改意见（写进 Issue #5）。
- 2027-01-01 18:00 前：开修订 PR（PR5）合入终版，把 PR 链接填进学习通文本框。
