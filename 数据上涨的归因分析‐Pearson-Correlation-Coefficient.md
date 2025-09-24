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

### 是否有活动相关性分析
Prompt  
```
编写Python, 打开 是否有活动.xlsx, 查看数据表的值
```

Code path in this repository: CASE-数据上涨/read_excel_data.py  
<img width="1092" height="285" alt="image" src="https://github.com/user-attachments/assets/10c04f45-cab7-4d71-b6cd-3a6802e8828f" />


Agent response:  
已成功完成了查看"是否有活动.xlsx"文件数据的任务。具体完成情况如下：

* 创建了Python脚本 `read_excel_data.py` ，使用pandas库读取Excel文件。
* 成功读取了"是否有活动.xlsx"文件，显示了数据表的详细信息：
> 数据表共有10行3列  
> 包含三个字段：日期、访问量和推广活动  
> 所有数据完整，没有缺失值  
> 数据类型分别为datetime64[ns]、int64和object  
* 显示了数据表的前5行内容，展示了2024年6月1日至6月5日的数据以及对应的访问量和推广活动状态。  
通过这个Python脚本，您可以清晰地查看Excel文件中的所有数据内容和结构信息。

Prompt 选中上一步数据结果作为上下文信息, 然后新加指令'计算 访问量 与推广活动 的相关系数 pearson系数'  
<img width="445" height="96" alt="image" src="https://github.com/user-attachments/assets/2f504a69-d0bf-4bea-84fd-c78df98c7795" /><br>
  
```
{
  "content":"Terminal#7-12 计算 访问量 与推广活动 的相关系数 pearson系数",
  "multiMedia":[],
  "parsedQuery":[
{"type":"terminal-selection",
"terminalId":"fd769784-c7fc-4055-8e30-64d412967faf",
"selection":"          日期   访问量 推广活动\r\n
                  0 2024-06-01  1000    无\r\n
                  1 2024-06-02  1500    无\r\n
                  2 2024-06-03  2000    有\r\n
                  3 2024-06-04  2500    有\r\n
                  4 2024-06-05  1800    有"
}

}
```

```
成功读取文件: 是否有活动.xlsx
数据表的形状: (10, 3)

数据表的前5行:

          日期   访问量 推广活动
0 2024-06-01  1000    无
1 2024-06-02  1500    无
2 2024-06-03  2000    有
3 2024-06-04  2500    有
4 2024-06-05  1800    有

数据表的列名:

['日期', '访问量', '推广活动']

数据表的基本信息:

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 10 entries, 0 to 9
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   日期      10 non-null     datetime64[ns]
 1   访问量     10 non-null     int64
 2   推广活动    10 non-null     object
dtypes: datetime64[ns](1), int64(1), object(1)
memory usage: 372.0+ bytes
None

缺失值统计:

日期      0
访问量     0
推广活动    0
dtype: int64

计算访问量与推广活动的Pearson相关系数:

访问量与推广活动的Pearson相关系数: 0.5642

转换后的数据集前5行:

          日期   访问量 推广活动  推广活动数值
0 2024-06-01  1000    无       0
1 2024-06-02  1500    无       0
2 2024-06-03  2000    有       1
3 2024-06-04  2500    有       1
4 2024-06-05  1800    有       1
```

### 不同维度的数据统计

Prompt "编写Python, 打开 不同维度的数据统计.xlsx, 查看数据表的值"

```JSON
{
  "content":"编写Python, 打开 不同维度的数据统计.xlsx, 查看数据表的值",
  "multiMedia":[],
  "parsedQuery":["编写Python, 打开 不同维度的数据统计.xlsx, 查看数据表的值"]
}
```
<img width="1270" height="592" alt="image" src="https://github.com/user-attachments/assets/be2728be-e5d4-4175-aeab-00c7796790b6" /><br>

Prompt  
```
如果有数值型数据, 计算维度之间的相关性矩阵
```
Generated code path:CASE-数据上涨/read_different_dimensions.py  
<img width="1544" height="651" alt="image" src="https://github.com/user-attachments/assets/96b10f88-2702-4a54-8a23-06ae8f3c357f" /><br>

<img width="1554" height="691" alt="image" src="https://github.com/user-attachments/assets/163e145c-87f9-4ff9-93b7-e54e510cf342" /><br>

Prompt: 选中数据表中源数据的前几行, 新增指令"访问量 与 新用户, 老用户之间的关系"
```
{"content":"Terminal#92-102 访问量 与 新用户, 老用户之间的关系.",
"multiMedia":[],
"parsedQuery":[{"type":"terminal-selection","terminalId":"fd769784-c7fc-4055-8e30-64d412967faf",
"selection":"
日期    访问量  新用户  老用户  日合系列        添益系列        丰裕系列        北京    杭州    深圳\r\n
2024-06-01 00:00:00     1000    400     600     300     200     500     300     400     300\r\n
2024-06-02 00:00:00     1500    700     800     400     300     800     500     600     400\r\n
2024-06-03 00:00:00     2000    1200    800     600     400     1000    700     800     500\r\n
2024-06-04 00:00:00     2500    1600    900     700     400     1400    650     1300    550\r\n
2024-06-05 00:00:00     1800    1000    800     500     400     900     650     750     400\r\n
2024-06-06 00:00:00     2200    1400    800     600     500     1100    750     850     600\r\n
2024-06-07 00:00:00     2400    1500    900     700     600     1100    850     950     600\r\n
2024-06-08 00:00:00     2600    1700    900     800     600     1200    850     1000    750\r\n
2024-06-09 00:00:00     3000    2100    900     900     700     1400    1000    1300    700\r\n
2024-06-10 00:00:00     3500    2500    1000    1000    800     1700    1300    1500    700",
}
```

<img width="779" height="891" alt="image" src="https://github.com/user-attachments/assets/e5a505ad-c671-488a-95d3-bd0568a156ae" /><br>

Prompt
```
帮我新建一个python脚本, 读取 不同维度的数据统计.xlsx 这个文件, 
绘制访问量与新用户, 老用户相关性的散点图和热力图和雷达图, 
生成的所有文件放在CorrelationCharts文件夹下.
```

Generated code:CASE-数据上涨/generate_correlation_charts.py  
result Charts:CASE-数据上涨/CorrelationCharts  

```Python
    # 提取需要分析的列
    analysis_df = df[['访问量', '新用户', '老用户']].copy()
    
    # 计算相关性矩阵
    corr_matrix = analysis_df.corr(method='pearson')
    print("相关性矩阵:")
    print(corr_matrix)
    print("\n")
    
    # 1. 绘制散点图矩阵
    print("绘制散点图矩阵...")
    plt.figure(figsize=(12, 10))
    # 创建自定义网格
    gs = GridSpec(3, 3)
    
    # 访问量与新用户的散点图
    ax1 = plt.subplot(gs[0, 1])
    sns.scatterplot(x='访问量', y='新用户', data=df, ax=ax1, color='blue', s=100)
    ax1.set_title('访问量与新用户的关系', fontsize=14)
    # 添加趋势线
    z = np.polyfit(df['访问量'], df['新用户'], 1)
    p = np.poly1d(z)
    ax1.plot(df['访问量'], p(df['访问量']), "r--")
    # 显示相关系数
    corr_visit_new = corr_matrix.loc['访问量', '新用户']
    ax1.text(0.05, 0.95, f'相关系数: {corr_visit_new:.4f}', 
             transform=ax1.transAxes, fontsize=12, 
             verticalalignment='top', bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5))
```

![相关性散点图矩阵](https://github.com/moxuemeivip/lulu-geek-AI-BA-2025/blob/Master/CASE-%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%B6%A8/CorrelationCharts/%E7%9B%B8%E5%85%B3%E6%80%A7%E6%95%A3%E7%82%B9%E5%9B%BE%E7%9F%A9%E9%98%B5.png)

![相关性热力图](https://github.com/moxuemeivip/lulu-geek-AI-BA-2025/blob/Master/CASE-%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%B6%A8/CorrelationCharts/%E7%9B%B8%E5%85%B3%E6%80%A7%E7%83%AD%E5%8A%9B%E5%9B%BE.png)

![访问量与用户雷达图](https://github.com/moxuemeivip/lulu-geek-AI-BA-2025/blob/Master/CASE-%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%B6%A8/CorrelationCharts/%E8%AE%BF%E9%97%AE%E9%87%8F%E4%B8%8E%E7%94%A8%E6%88%B7%E9%9B%B7%E8%BE%BE%E5%9B%BE.png)

![时间序列趋势图](https://github.com/moxuemeivip/lulu-geek-AI-BA-2025/blob/Master/CASE-%E6%95%B0%E6%8D%AE%E4%B8%8A%E6%B6%A8/CorrelationCharts/%E6%97%B6%E9%97%B4%E5%BA%8F%E5%88%97%E8%B6%8B%E5%8A%BF%E5%9B%BE.png)



Notes  
```PowerShell
git config --global user.email "moxuemeivip@126.com"
git config --global user.name "moxuemeivip"

cd C:\lulu-geek-AI-BA-2025
git init

git remote add origin https://github.com/moxuemeivip/lulu-geek-AI-BA-2025.git

git pull origin Master

该路径下所有文件
git add .

git commit -m "Initial commit with cases"

git branch -M Master

git push -u origin Master

```








