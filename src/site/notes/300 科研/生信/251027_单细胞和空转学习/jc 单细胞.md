---
{"title":"jc 单细胞","time":"2026-04-19 周日","tags":null,"dg-publish":true,"permalink":"/300 科研/生信/251027_单细胞和空转学习/jc 单细胞/","dgPassFrontmatter":true,"created":"2026-04-19T10:08:00.897+08:00","updated":"2026-04-21T16:37:07.849+08:00","dg-note-properties":{"title":"jc 单细胞","time":"2026-04-19 周日","tags":null}}
---

# jc 单细胞
# 将 v5 的 Assay5 转换为传统 Assay（v3/v4 结构）
seurat_annotated[["RNA"\|"RNA"]] <- as(object = seurat_annotated[["RNA"\|"RNA"]], Class = "Assay")

| 你的目标基因集              | 可融入的 scop 分析             | 故事逻辑                            |
|----------------------|--------------------------|---------------------------------|
| CDHR2, GPD1, DCXR... | RunGSVA (跨组比较)           | “我的目标基因集在MASLD/MASH中总体活性更高”     |
| CDHR2 (单基因)          | RunDEtest (跨组比较)         | “关键基因CDHR2在MASH中特异性高表达”         |
| CDHR2 (单基因)          | RunDynamicFeatures (拟时序) | “CDHR2的表达量随着疾病恶化而持续上升”          |
| CDHR2 (单基因)          | RunCellChat (细胞通讯)       | “高表达CDHR2的肝细胞与星状细胞通讯增强”         |
| CDHR2 (单基因)          | FeatureDimPlot (可视化)     | “在UMAP图上，CDHR2高表达细胞主要聚集在MASH区域” |
一个典型的高级分析流程可以是：

1. **宏观差异**：`RunDEtest` + `RunProportionTest` 揭示疾病引起的变化。
    
2. **轨迹构建**：`RunSlingshot` + `RunDynamicFeatures` 重建疾病进展路径。
    
3. **机制聚焦**：`RunGSVA` + `RunCellChat` 解析目标基因集在其中的功能和网络。
    
4. **结果验证**：`RunCellRank` + `RunSCVELO` 预测关键细胞和基因的命运。




![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20260419100837788.jpg)
自动注释scType

| 分析需求     | scop 提供的解决方案                                |
|----------|---------------------------------------------|
| 细胞通讯     | CellChat、CellPhoneDB、NicheNet、MultiNicheNet |
| 可视化      | UMAP、热图、小提琴图、气泡图、Shiny 交互式应用                |
| 拟时序/轨迹分析 | Monocle3、Slingshot、CellRank、CytoTRACE 2     |
| RNA 速率分析 | scVelo                                      |
| 代谢分析     | scMetabolism、GSEA                           |
| 差异分析/富集  | 差异表达分析、过表达分析 (ORA)、基因集富集分析 (GSEA)           |
| 数据整合     | Harmony、scVI、MNN 等多种去批次方法                   |



方法和结果：使用18个已发表的“金标准”数据集，评测了14个目前常用的差异分析方法，pseudobulks方法要优于single

cell分析方法，指出现在的很多发表的差异分析方法是错误的，会有太多的假阳性。

n

原因：single-cell方法拿到的每个细胞表达量都不高，并且很离散（存在很多0表达量），而pseudobulks进行了一步整合，就

大大减少了0表达量的情况（即使某些基因表达量本身就比较低）。所以作者怀疑是基因表达量低，导致single-cell方法不准确。、



![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20260419101345160.jpg)
schwann
mesothelial
myeloid
