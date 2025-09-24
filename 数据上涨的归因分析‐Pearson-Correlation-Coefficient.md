在数据分析领域，Pearson相关系数（Pearson Correlation Coefficient）是衡量两个变量之间线性相关程度的常用统计指标。下面我来详细说明它的定义、适用场景、举例，并介绍在 Power BI 中如何计算和可视化它。  

# 📌 一、Pearson系数定义  
Pearson相关系数是一个介于 -1 到 1 之间的值，表示两个变量之间的线性关系强度和方向：  

+1：完全正相关（一个变量增加，另一个也增加）  
0：无线性相关  
-1：完全负相关（一个变量增加，另一个减少）  
其数学公式为：  
<img width="381" height="90" alt="image" src="https://github.com/user-attachments/assets/98d361aa-10db-498e-9612-cc61373dd038" /><br>

# 📌 二、适用场景  
Pearson系数适用于以下场景：  

* 探索变量之间的线性关系（如销售额与广告支出）  
* 特征选择（在机器学习中筛选与目标变量高度相关的特征）
* 金融分析（如股票之间的相关性）
* 医学研究（如药物剂量与治疗效果之间的关系）

# 📌 三、举例说明
假设你在分析一个电商平台的数据：  
<img width="493" height="291" alt="image" src="https://github.com/user-attachments/assets/8382e998-cc73-4fc7-993d-36b8cd3e9354" /><br>
这两个变量之间呈现出完美的线性正相关，Pearson系数为 +1。   

# 📌 四、在 Power BI 中计算 Pearson 系数  
Power BI 本身没有内置的 CORREL 函数，可以通过以下(DAX 自定义函数)方式实现：  
用 DAX 创建一个计算 Pearson 系数的度量, 将 'Table' 替换为你的数据表名，[X] 和 [Y] 替换为你要分析的字段  
```DAX
PearsonCorrelation =
VAR MeanX = AVERAGEX(ALL('Table'), 'Table'[X])
VAR MeanY = AVERAGEX(ALL('Table'), 'Table'[Y])
VAR Numerator = 
    SUMX(
        ALL('Table'),
        ('Table'[X] - MeanX) * ('Table'[Y] - MeanY)
    )
VAR Denominator = 
    SQRT(
        SUMX(ALL('Table'), POWER('Table'[X] - MeanX, 2)) *
        SUMX(ALL('Table'), POWER('Table'[Y] - MeanY, 2))
    )
RETURN
    DIVIDE(Numerator, Denominator)
```

# 📌 五、在 Power BI 中可视化相关性  
以下是几种推荐的可视化方式：  
✅ 1. 散点图（Scatter Chart）

适合展示两个变量之间的关系。  
可以直观地看到是否存在线性趋势。  

✅ 2. 热力图（Heatmap）  
 
如果你有多个变量，可以用矩阵形式展示它们之间的相关系数。  
需要借助自定义视觉对象，如 Correlation Plot by MAQ Software 或 Heatmap visual。  

✅ 3. 条形图或雷达图  

展示多个变量与目标变量的相关性强度。  

# 📌 六、在 TRAE CN 中用python可视化相关性

Prompt  
```

```

