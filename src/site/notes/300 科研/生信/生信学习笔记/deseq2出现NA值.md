---
{"title":"deseq2出现NA值","time":"2025-09-29 周一","tags":null,"dg-publish":true,"permalink":"/300 科研/生信/生信学习笔记/deseq2出现NA值/","dgPassFrontmatter":true,"created":"2025-09-29T12:55:33.000+08:00","updated":"2026-04-07T10:28:36.279+08:00","dg-note-properties":{"title":"deseq2出现NA值","time":"2025-09-29 周一","tags":null}}
---

# deseq2出现NA值
[(65 封私信 / 99+ 条消息) bulk RNA-seq | 下游分析 | 差异分析 DESeq2-补1-统计结果缺失值 - 知乎](https://zhuanlan.zhihu.com/p/720072779)

2 人赞同了该文章

仔细观察`DESeq2`的结果可以发现很多基因的结果包含NA，最终获得的可用数据（删除存在缺失值的行）比初始输入少了很多：

```text
res <- results(dds, contrast = c("group_list","Tumor","Normal"))# 默认pAdjustMethod = "BH"
resOrdered <- res[order(res$padj),]
head(resOrdered)
DEG <- as.data.frame(resOrdered);dim(DEG) #[1] 36004     6
DEG_DESeq2 <- na.omit(DEG);dim(DEG_DESeq2) #[1] 22184     6
```

这一点已经有大佬分享了详细的讲解：《**[DESeq2, Why are some p values set to NA?](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzkwODUyOTYzMw%3D%3D%26mid%3D2247485728%26idx%3D1%26sn%3Ddd7a2b7944cbc4cb6e51ddd28422c567%26scene%3D21%23wechat_redirect)**》这里“拾人牙慧”做一下自己的笔记。

为了更好演示，这里采用与之前**[bulk RNA-seq | 下游分析 | 差异分析 DESeq2](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzkwNDQwMDI5NQ%3D%3D%26mid%3D2247488149%26idx%3D1%26sn%3Db402db9268122ddfc8c8f43fec7f1f3b%26scene%3D21%23wechat_redirect)**中不同的演示数据。从[TCGA-COAD](https://zhida.zhihu.com/search?content_id=248146614&content_type=Article&match_order=1&q=TCGA-COAD&zhida_source=entity)、[GTEx](https://zhida.zhihu.com/search?content_id=248146614&content_type=Article&match_order=1&q=GTEx&zhida_source=entity)各随机抽取5个样本，未去批次、未执行任何分析前过滤。不去批次的数据，[GAPDH](https://zhida.zhihu.com/search?content_id=248146614&content_type=Article&match_order=1&q=GAPDH&zhida_source=entity)差异显著，你还敢用吗？

```text
DEG[c("GAPDH","KRAS","TP53","A2ML1-AS1","A2ML1-AS2","AA06",
      "ACTL8","AFAP1-AS1","AGR2","5_8S_rRNA","5S_rRNA","7SK"),]
#              baseMean log2FoldChange     lfcSE        stat       pvalue         padj
#GAPDH     7.776481e+04     1.51302010 0.3219771  4.69915508 0.0000026124 2.918101e-05
#KRAS      2.842720e+03    -0.28724472 0.3648755 -0.78724040 0.4311411488 5.721037e-01
#TP53      2.929914e+03     1.52679529 0.5131742  2.97519858 0.0029279894 1.164686e-02
#A2ML1-AS1 0.000000e+00             NA        NA          NA           NA           NA
#A2ML1-AS2 0.000000e+00             NA        NA          NA           NA           NA
#AA06      0.000000e+00             NA        NA          NA           NA           NA
#ACTL8     2.130792e+02     5.88292866 1.6649981  3.53329451           NA           NA
#AFAP1-AS1 3.743209e+02     5.13165570 1.4124526  3.63315257           NA           NA
#AGR2      4.621359e+04     2.40142011 1.2151141  1.97629179           NA           NA
#5_8S_rRNA 1.883827e-01     1.25332268 3.1607470  0.39652736 0.6917160251           NA
#5S_rRNA   1.507993e-01    -0.47788831 3.1607470 -0.15119474 0.8798221016           NA
#7SK       7.429364e-02     0.09918106 3.1607470  0.03137899 0.9749672945           N
```

为什么有这么多的缺失值`DESeq2`官方文档里给出了答案：

> If within a row, all samples have zero counts, the `baseMean` column will be zero, and the log2 fold change estimates, _p_ value and adjusted _p_ value will all be set to `NA`.  
> If a row contains a sample with an extreme count outlier then the _p_ value and adjusted _p_ value will be set to `NA`. These outlier counts are detected by Cook’s distance.  
> If a row is filtered by automatic independent filtering, for having a low mean normalized count, then only the adjusted _p_ value will be set to `NA`.

**1、这个基因在所有样本中都没有检测到，即count在所有样本中均为0。**

- baseMean列会被设置为零，因为它是所有样本计数的平均值。
- log2 fold change将被设置为NA，因为没有变化可以估计。
- p value和 adjusted p value也将被设置为NA，因为在没有变化的情况下，无法进行统计显著性测试。

```text
head(DEG[which(DEG$baseMean == 0),],5)
#          baseMean log2FoldChange lfcSE stat pvalue padj
#A2ML1-AS1        0             NA    NA   NA     NA   NA
#A2ML1-AS2        0             NA    NA   NA     NA   NA
#AA06             0             NA    NA   NA     NA   NA
Mergedata_Count[c("A2ML1-AS1","A2ML1-AS2","AA06"),]
#          TCGA1 TCGA2 TCGA3 TCGA4 TCGA5 GTEx1 GTEx2 GTEx3 GTEx4 GTEx5
#A2ML1-AS1     0     0     0     0     0     0     0     0     0     0
#A2ML1-AS2     0     0     0     0     0     0     0     0     0     0
#AA06          0     0     0     0     0     0     0     0     0     0
```

**2、这个基因在其中一个样本存在极端异常值。**这可能会对统计分析产生重大影响，导致结果不可靠。异常值是基于Cook's distance检测的。

- 在这种情况下，p value和adjusted p value将被设置为NA，表明由于异常值的存在，我们不能信赖这些统计值。

```text
head(DEG[which(is.na(DEG$pvalue)) & DEG$baseMean > 0),],3)
head(DEG[which(is.na(DEG$pvalue) & DEG$baseMean > 100),],3)
#            baseMean log2FoldChange    lfcSE     stat pvalue padj
#ACTL8       213.0792       5.882929 1.664998 3.533295     NA   NA
#AFAP1-AS1   374.3209       5.131656 1.412453 3.633153     NA   NA
#AGR2      46213.5884       2.401420 1.215114 1.976292     NA   NA
Mergedata_Count[c("ACTL8","AFAP1-AS1","AGR2"),]
#           TCGA1 TCGA2 TCGA3 TCGA4 TCGA5 GTEx1 GTEx2 GTEx3 GTEx4 GTEx5
#ACTL8         17  2201    23    16    21    25     0     0     0    22
#AFAP1-AS1      8  3992     8    39     1    47    27    31     8    21
#AGR2      228950 35294  8445 25846  7184 49212  4874    20 15364 25289
```

可以看到样本“TCGA2”的ACTL8、AFAP1-AS1表达异常升高，样本“GTEx3”的AGR2表达异常降低。

**3、这个基因在所有样本中表达都极低。**

- 如果某个基因的平均normalized count数值很低，它将被自动过滤。因为这种情况下即使p value很小，仍可能没有生物学意义（太小的话测不测的准都难说）。此时adjusted p value会被设置为NA，这表明该基因没有通过独立过滤的检验，但原始的p value会有具体数值。

```text
head(DEG[which(is.na(DEG$padj) & DEG$baseMean > 0),],3)
#            baseMean log2FoldChange    lfcSE        stat    pvalue padj
#5_8S_rRNA 0.18838270     1.25332268 3.160747  0.39652736 0.6917160   NA
#5S_rRNA   0.15079933    -0.47788831 3.160747 -0.15119474 0.8798221   NA
#7SK       0.07429364     0.09918106 3.160747  0.03137899 0.9749673   NA
Mergedata_Count[c("5_8S_rRNA","5S_rRNA","7SK"),]
#          TCGA1 TCGA2 TCGA3 TCGA4 TCGA5 GTEx1 GTEx2 GTEx3 GTEx4 GTEx5
#5_8S_rRNA     0     0     1     0     0     0     0     0     0     0
#5S_rRNA       0     0     0     0     0     1     0     0     0     1
#7SK           0     0     0     0     0     0     1     0     0     0
normalized_counts <- counts(dds, normalized = TRUE)
normalized_counts[c("5_8S_rRNA","5S_rRNA","7SK"),]
#          TCGA1 TCGA2    TCGA3 TCGA4 TCGA5     GTEx1     GTEx2 GTEx3 GTEx4     GTEx5
#5_8S_rRNA     0     0 1.883827     0     0 0.0000000 0.0000000     0     0 0.0000000
#5S_rRNA       0     0 0.000000     0     0 0.7639741 0.0000000     0     0 0.7440193
#7SK           0     0 0.000000     0     0 0.0000000 0.7429364     0     0 0.0000000
apply(normalized_counts[c("5_8S_rRNA","5S_rRNA","7SK"),],1,mean)
# 5_8S_rRNA    5S_rRNA        7SK 
#0.18838270 0.15079933 0.07429364 
```

**综上所述存在三种情况：**

- **基因在所有样本中都没有检测到，即count在所有样本中均为0。**baseMean列为0，其他所有列均设置为NA；
- **基因在部分样本存在极端异常值。**这可能会对统计分析产生重大影响，导致结果不可靠。此时p value和padj两列将被设置为NA；
- **基因在所有样本中的平均表达值极低。**这种情况即使p value很小，仍可能没有生物学意义。此时只有padj列会被设置为NA，但原始的p value仍会有具体数值。

第三种情况的独立过滤（`independentFiltering`）是可以关闭的，关闭后，低表达基因也获得了adjusted p value。但是这些低表达基因的检测准确性的确堪忧，关闭有必要吗？

```text
res <- results(dds, contrast = c("Group","Tumor","Normal"),independentFiltering = FALSE)
resOrdered <- res[order(res$padj),]
DEG_2 <- as.data.frame(resOrdered);dim(DEG_2) #[1] 55291     6
DEG_DESeq2_2 <- na.omit(DEG_2);dim(DEG_DESeq2_2) #[1] 28187     6
table(is.na(DEG_2$pvalue),is.na(DEG_2$padj))
#        FALSE  TRUE
#  FALSE 28187     0
#  TRUE      0  7817
table(is.na(DEG$pvalue),is.na(DEG$padj))       
#        FALSE  TRUE
#  FALSE 22184  6003
#  TRUE      0  7817
```

### **参考文章**

**1、在生信的坑里挖呀挖呀挖：[DESeq2, Why are some p values set to NA?](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzkwODUyOTYzMw%3D%3D%26mid%3D2247485728%26idx%3D1%26sn%3Ddd7a2b7944cbc4cb6e51ddd28422c567%26scene%3D21%23wechat_redirect)**

**2、Analyzing RNA-seq data with DESeq2**