---
{"title":"R语言实践","time":"2025-06-29 周日","tags":null,"dg-publish":true,"permalink":"/300 科研/生信/数据库/Nhanes/R语言实践/","dgPassFrontmatter":true,"created":"2026-09-24T19:47:59.375+08:00","updated":"2025-07-03T16:51:09.000+08:00","dg-note-properties":{"title":"R语言实践","time":"2025-06-29 周日","tags":null}}
---

# R语言实践
VD文章
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629214444614.jpg)

![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629210905547.jpg)
#分析协变量定义
vars<-c("Age")
#分类变量定义为fvars
fvars<-c("Age_new")
#tableone包开展不加权批量差异性分析
Svytab2<-CreateTableOne(vars=vars,
             strata ="Obesity",data =dat,
                 factorVars =fvars)
print(Svytab2,showAllLevels=T)
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629211021825.jpg)
绝对数：加权后美国人口，括号内加权后构成比，p值要看加权后的
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629211104844.jpg)
绝对数对了，构成比不是加权的了

两个表合并一下

针对暴露的分组差异性分析
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629211452258.jpg)

![Uploading file...2i7wf]()

协变量对VD的影响
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629211534751.jpg)

![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629211752740.jpg)

![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629212533361.jpg)

![](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629214703603.jpg)

![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629212816539.jpg)

![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629213310836.jpg)
一般中国文章用1234
vd——3是中位数
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629213504266.jpg)
![image.png](https://maple-forest-1315227141.cos.ap-nanjing.myqcloud.com/20250629213526871.jpg)
