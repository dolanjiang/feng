---
{"title":"fengred包","time":"2026-03-16 周一","tags":null,"dg-publish":true,"permalink":"/300 科研/生信/fengred包/","dgPassFrontmatter":true,"created":"2026-03-16T22:29:07.402+08:00","updated":"2026-04-03T11:13:40.103+08:00","dg-note-properties":{"title":"fengred包","time":"2026-03-16 周一","tags":null}}
---

# fengred包
  options(BioC_mirror = "https://mirrors.ustc.edu.cn/bioc")

```R
devtools::load_all()
devtools::document()
devtools::install("~/控制区/脚本/fengred")

rm(list = ls())
if ("fengred" %in% .packages()) detach("package:fengred", unload = TRUE)
devtools::install("~/控制区/脚本/fengred")

library(fengred)
package()
feature_preprocess(species = "mouse" )
feature_differential_analysis(enrich_orgdb = "org.Hs.eg.db")
clinical_preprocess()
clinical_differential_analysis()
intersection()
```
后续分析
1. clinical_preprocess()
2. clinical_differential_analysis()
3. feature_enrichment_analysis：只需要差异基因、蛋白、代谢物列表和logfc
	1. 富集分析：GO、KEGG、REACTOME。
	2. GSEA (基因集富集分析)。需要额外准备基因集。
	3. PPI：**分析内容**：将你的差异分子映射到 String 或 KEGG 数据库，构建互作网络。
4. feature_clinical_wgcna：WGCNA (加权基因共表达网络分析)。需要分组等临床特征和未缩放的数据矩阵。
5. feature_clinical_lasso：LASSO 回归 (Least Absolute Shrinkage and Selection Operator)+列线图 (Nomogram) + 校准曲线。需要分组等临床特征和数据矩阵。
6. feature_clinical_correlation：关联分析 (Correlation with Clinical Traits)*  +偏相关分析 ：将每个分子的表达量与 BMI、血糖值等连续变量或分类变量的临床特征做散点图和相关性分析或偏相关分析。需要分组等临床特征和数据矩阵。
`feature_functional_enrichment()` 函数


feature_preprocess：
1. **预处理流程完整**：缺失率过滤 → IQR低方差过滤 → 低丰度过滤 → 缺失值插补 → 样本归一化 → 离群检测（含交互） → 数据转换 → 数据缩放 → ID转换 → 结果归档 → Nature风格绘图。
2. **离群检测时机正确**：在样本归一化之后、数据转换/缩放之前进行，避免了尺度变换对离群判断的干扰。
3. **交互式离群选择**：通过 `interactive_mode = TRUE` 可弹出PCA图，支持文本输入或图形点击修改离群列表，大幅提升用户参与度。
4. **插补后安全处理**：对数转换前强制将非正数替换为最小正值的1/5，避免转换错误。
5. **输出规范**：自动创建带时间戳的版本文件夹，分类保存原始数据、处理结果、可视化图片，并生成日志、RData 及详细报告。


machine_learning_preprocess：
表头

| Protein.Ids                             | OB092   | OB081    | OB096    |
|-----------------------------------------|---------|----------|----------|
| Group                                   | MASLD   | MASLD    | MASLD    |
| A0A024RBG1;Q9NZJ9                       | NA      | NA       | NA       |
| A0A075B6H7;A0A0C4DH90;A0A0C4DH55;P01624 | 8419750 | 19963000 | 20306800 |
| A0A075B6H9                              | 749056  | 1279090  | 2192000  |





machine_learning(bootstrap_stability = TRUE,calibrate_model = TRUE,optimize_threshold = TRUE,do_dca = TRUE,do_nri_idi = TRUE)