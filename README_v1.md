# 选题潜力初筛分类器（选题潜力初筛 · 内容运营/选题编辑岗）

> 《大数据与人工智能》课程核心实践 · 单人组 · 零泄漏、可复现、知道自身边界的分类器实验

## 一句话说明
在**视频发布时刻**，只用当时已拿得到的信息（账号历史热度、发布时段、内容形式、标题文本），预测这条作品是否会达到**相对本账号此前历史中位数 ≥2 倍**的高传播表现。点赞/观看/评论等发布后结果**只用于打标签，绝不入模**。

## 一键复现（核心指标）
```bash
pip install -r requirements.txt
python src/evaluate.py       # 用随包 data/analysis_table.csv 复算全部核心指标
```
运行 `python src/evaluate.py` 即可复算出报告中的三档 Macro-F1、混淆矩阵条数、Precision/Recall 与分组审计结果（输出到 `data/results/summary.json`）。随机种子 `SEED=20261231` 固定，结果确定。

可选：如需从原始数据重建分析表，先从 Kaggle 下载 `datasnaek/youtube-new` 的 `USvideos.csv` 放到仓库上级目录 `data_raw/USvideos.csv`，再运行 `python src/prepare_data.py`（生成脱敏后的 `data/analysis_table.csv`）。原始大文件不随仓库提交。

## 目录结构
```
DATA_CARD.md                 数据集卡片：分析单元、特征白名单、预测时刻可得性、打标与观察窗
MODEL_CARD.md                模型卡片：三档对照、阈值取舍、指标、审计、边界
REFORMS精简自查清单.md         提交前逐条自查
答辩抽问速查卡.md             12-31 课堂三类抽问的应答锚点
GitHub协作指引.md             单人组 Issue/PR 模板与自我复查记录
学习通文本框填报.md           可直接复制的填报文本
requirements.txt
src/prepare_data.py          数据清洗、去重、相对打标、特征构造
src/evaluate.py              一键复现核心评测
src/export_demo.py           导出真实模型参数供 demo（公式与 sklearn 误差 0.0）
src/make_report.py           生成评测报告 PDF 与汇报 PPT
src/blind_test_analyze.py    20 条盲测填写后的一键分析
data/analysis_table.csv      脱敏后的分析表（X 允许列 + 仅标签列）
data/results/                评测结果表、混淆矩阵、分组审计、错例、盲测凭证模板
figures/                     阶梯对照图、混淆矩阵图
demo/index.html              进阶加分项：作品集首页 + 真实模型驱动的交互预测演示
report/                      评测与审计报告 PDF、12-31 汇报演示
```

## 防泄漏承诺
1. **X 白名单**：见 `DATA_CARD.md` 第 4 节；账号历史列严格用 `shift(1).expanding()` 只取发布时刻之前的历史视频。
2. **Y 仅标签**：`views / likes / dislikes / comment_count / propagation_ratio / n_trending_days / y` 不进入任何模型输入。
3. **锁死测试集**：按发布时间切分，dev 上调阈值与选模型，test 只评估一次，不反复调参。
4. **稳定观察窗**：剔除发布距数据截止日 <14 天的新内容。

## 20 条盲测原始凭证（重要）
`data/results/blind_test_template.xlsx` 含 20 条匿名测试样本与真实模型建议；**纯人工判定、耗时、时间戳留空**，需本人按"先纯人工 → 再看建议重判"顺序真实填写并截图留证，随后运行 `src/blind_test_analyze.py`。本仓库不代填、不伪造任何人工记录。

## GitHub 协作与合规
- 本仓库不含 API Key、Cookie、账号密码、个人隐私，也不含 `data_raw/`、`wheels/`、`.venv/`、`node_modules/` 等大体积目录（见 `.gitignore`）。
- 单人组：所有改动由本人提交，PR 描述下记录自我复查与取舍理由。
