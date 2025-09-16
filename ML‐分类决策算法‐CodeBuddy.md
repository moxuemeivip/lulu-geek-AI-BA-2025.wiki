# [CodeBuddy IDE download](https://copilot.tencent.com/ide/) 

[DeepSeek V3.1 发布，采用了混合推理架构](https://www.infoq.cn/article/9Y8qGo3izA5R78JEgYl2)

Cursor 免费额度已用完:  
<img width="412" height="218" alt="image" src="https://github.com/user-attachments/assets/c31beef1-52ab-476d-9eee-340d8128234e" /><br>
<img width="887" height="522" alt="image" src="https://github.com/user-attachments/assets/856b2e44-684c-4555-b3a0-71a466c3c0b0" /><br>


Try other free tools(CodeBuddy) with limited models:  
<img width="487" height="209" alt="image" src="https://github.com/user-attachments/assets/12b95096-9c4c-42ff-9698-ec1f789b4465" /><br>

# 读取数据表字段含义  
```
用Python帮我查看policy_data.xlsx 的数据表字段含义, 以及前5行数据
```

<img width="774" height="622" alt="image" src="https://github.com/user-attachments/assets/7b3eba00-d381-4f72-9de5-99f7db133db4" /><br>

<img width="775" height="874" alt="image" src="https://github.com/user-attachments/assets/0253f8a1-55c8-4937-acd1-f0f56979aa11" /><br>
<img width="558" height="166" alt="image" src="https://github.com/user-attachments/assets/7e55ece8-d42a-488a-8725-f6a400729aac" /><br>



```Python
import pandas as pd
import numpy as np

# 读取Excel文件
data = pd.read_excel('policy_data.xlsx')

# 显示数据表的基本信息
print("数据表基本信息:")
print(f"行数: {data.shape[0]}, 列数: {data.shape[1]}")
print("\n数据表字段:")
for col in data.columns:
    print(f"- {col}")

# 显示数据类型
print("\n数据类型:")
print(data.dtypes)

# 显示前5行数据
print("\n前5行数据:")
print(data.head(5).to_string())

# 显示字段的基本统计信息
print("\n数值型字段的基本统计信息:")
print(data.describe().to_string())
```

# Prompt尝试分析关键特征  
```
帮我查看
1)年龄分布
2)性别差异
3)出生地区与投保所在地区的关联
```

<img width="778" height="779" alt="image" src="https://github.com/user-attachments/assets/b4fbcdd5-da81-42d0-ba16-7961ce31f945" /><br>
<img width="1459" height="739" alt="image" src="https://github.com/user-attachments/assets/2e51183b-10f4-449e-97af-6e3212c0fae8" /><br>
<img width="1153" height="594" alt="image" src="https://github.com/user-attachments/assets/9531f3ae-444e-4a55-b484-8a1722ee3e1c" /><br>
<img width="611" height="383" alt="image" src="https://github.com/user-attachments/assets/198f1683-13eb-490d-9dd7-674497bfabd1" /><br>

# 尝试用可解释比较强的回归模型分析   
若准确率比较高, 加上这种模型的可解释性有点, 将是完美的选择  
``` 
我想用逻辑回归 对renewal进行分类建模
```
<img width="776" height="808" alt="image" src="https://github.com/user-attachments/assets/f134c750-6380-4c0b-986a-784074b86c21" /><br>
<img width="343" height="144" alt="image" src="https://github.com/user-attachments/assets/42183d31-da29-4a74-8ddc-dddf046e3282" /><br>

<img width="1035" height="863" alt="image" src="https://github.com/user-attachments/assets/df008e3b-8a1e-447f-a961-03dc14977997" /><br>
<img width="749" height="591" alt="image" src="https://github.com/user-attachments/assets/bdba5d5a-ee5a-4b11-9f1c-c6f441bf2ccf" /><br>

```Python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score, GridSearchCV
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.linear_model import **LogisticRegression**
from sklearn.metrics import classification_report, confusion_matrix, roc_curve, auc, accuracy_score
from sklearn.impute import SimpleImputer
import warnings
import sys
warnings.filterwarnings('ignore')

# 将输出重定向到文件
output_file = open('logistic_regression_results.txt', 'w', encoding='utf-8')
sys.stdout = output_file

# 设置中文显示
plt.rcParams['font.sans-serif'] = ['SimHei']  # 用来正常显示中文标签
plt.rcParams['axes.unicode_minus'] = False  # 用来正常显示负号

print("="*80)
print("寿险客户续保预测 - 逻辑回归模型")
print("="*80)

# 1. 数据加载与探索
print("\n1. 数据加载与探索")
print("-"*50)

# 读取数据
data = pd.read_excel('policy_data.xlsx')
print(f"数据集大小: {data.shape}")

# 查看目标变量分布
print("\n目标变量(renewal)分布:")
renewal_counts = data['renewal'].value_counts()
print(renewal_counts)
print(f"续保率: {renewal_counts['Yes'] / len(data) * 100:.2f}%")

# 2. 数据预处理
print("\n2. 数据预处理")
print("-"*50)

# 检查缺失值
print("\n检查缺失值:")
missing_values = data.isnull().sum()
print(missing_values[missing_values > 0] if missing_values.any() > 0 else "无缺失值")

# 将目标变量转换为二进制
data['renewal_binary'] = (data['renewal'] == 'Yes').astype(int)
print("\n目标变量转换为二进制:")
print(data['renewal_binary'].value_counts())

# 特征选择
# 排除不需要的列：policy_id(ID列), renewal(原始目标变量), policy_start_date, policy_end_date(日期列)
features = data.drop(['policy_id', 'renewal', 'renewal_binary', 'policy_start_date', 'policy_end_date'], axis=1)

# 识别数值型和分类型特征
numeric_features = features.select_dtypes(include=['int64', 'float64']).columns.tolist()
categorical_features = features.select_dtypes(include=['object']).columns.tolist()

print("\n数值型特征:")
print(numeric_features)
print("\n分类型特征:")
print(categorical_features)

# 3. 特征工程
print("\n3. 特征工程")
print("-"*50)

# 创建预处理管道
numeric_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler())
])

categorical_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='most_frequent')),
    ('onehot', OneHotEncoder(handle_unknown='ignore'))
])

preprocessor = ColumnTransformer(
    transformers=[
        ('num', numeric_transformer, numeric_features),
        ('cat', categorical_transformer, categorical_features)
    ])

# 4. 模型构建
print("\n4. 模型构建")
print("-"*50)

# 准备数据
X = features
y = data['renewal_binary']

# 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
print(f"训练集大小: {X_train.shape}, 测试集大小: {X_test.shape}")

# 创建逻辑回归模型管道
model = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('classifier', LogisticRegression(random_state=42, max_iter=1000))
])

# 5. 模型训练与评估
print("\n5. 模型训练与评估")
print("-"*50)

# 训练模型
model.fit(X_train, y_train)

# 在测试集上评估
y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)[:, 1]

# 计算准确率
accuracy = accuracy_score(y_test, y_pred)
print(f"准确率: {accuracy:.4f}")

# 分类报告
print("\n分类报告:")
print(classification_report(y_test, y_pred, target_names=['不续保', '续保']))

# 混淆矩阵
print("\n混淆矩阵:")
cm = confusion_matrix(y_test, y_pred)
print(cm)

# 计算ROC曲线
fpr, tpr, _ = roc_curve(y_test, y_pred_proba)
roc_auc = auc(fpr, tpr)
print(f"\nAUC: {roc_auc:.4f}")

# 6. 模型优化
print("\n6. 模型优化")
print("-"*50)

# 使用网格搜索优化超参数
param_grid = {
    'classifier__C': [0.01, 0.1, 1, 10, 100],
    'classifier__solver': ['liblinear', 'lbfgs'],
    'classifier__penalty': ['l1', 'l2']
}

# 注意：liblinear求解器支持l1和l2正则化，而lbfgs只支持l2正则化
# 创建一个自定义参数列表，避免不兼容的组合
param_list = [
    {'classifier__C': [0.01, 0.1, 1, 10, 100], 'classifier__solver': ['liblinear'], 'classifier__penalty': ['l1', 'l2']},
    {'classifier__C': [0.01, 0.1, 1, 10, 100], 'classifier__solver': ['lbfgs'], 'classifier__penalty': ['l2']}
]

grid_search = GridSearchCV(model, param_list, cv=5, scoring='roc_auc', n_jobs=-1)
grid_search.fit(X_train, y_train)

print(f"最佳参数: {grid_search.best_params_}")
print(f"最佳交叉验证分数: {grid_search.best_score_:.4f}")

# 使用最佳模型进行预测
best_model = grid_search.best_estimator_
y_pred_best = best_model.predict(X_test)
y_pred_proba_best = best_model.predict_proba(X_test)[:, 1]

# 评估最佳模型
accuracy_best = accuracy_score(y_test, y_pred_best)
print(f"\n最佳模型准确率: {accuracy_best:.4f}")

print("\n最佳模型分类报告:")
print(classification_report(y_test, y_pred_best, target_names=['不续保', '续保']))

# 计算最佳模型的ROC曲线
fpr_best, tpr_best, _ = roc_curve(y_test, y_pred_proba_best)
roc_auc_best = auc(fpr_best, tpr_best)
print(f"\n最佳模型AUC: {roc_auc_best:.4f}")

# 7. 特征重要性分析
print("\n7. 特征重要性分析")
print("-"*50)

# 获取逻辑回归系数
# 由于使用了OneHotEncoder，我们需要获取特征名称
preprocessor = best_model.named_steps['preprocessor']
classifier = best_model.named_steps['classifier']

# 获取数值特征名称
numeric_features_transformed = numeric_features

# 获取分类特征转换后的名称
ohe = preprocessor.named_transformers_['cat'].named_steps['onehot']
categorical_features_transformed = ohe.get_feature_names_out(categorical_features)

# 合并所有特征名称
feature_names = list(numeric_features_transformed) + list(categorical_features_transformed)

# 获取系数
coefficients = classifier.coef_[0]

# 创建特征重要性DataFrame
feature_importance = pd.DataFrame({
    'Feature': feature_names,
    'Coefficient': coefficients
})

# 按系数绝对值排序
feature_importance['Abs_Coefficient'] = feature_importance['Coefficient'].abs()
feature_importance = feature_importance.sort_values('Abs_Coefficient', ascending=False)

print("\n特征重要性(前20):")
print(feature_importance.head(20))

# 8. 可视化
print("\n8. 可视化")
print("-"*50)

# 绘制ROC曲线
plt.figure(figsize=(10, 8))
plt.plot(fpr, tpr, label=f'基础模型 (AUC = {roc_auc:.4f})')
plt.plot(fpr_best, tpr_best, label=f'优化模型 (AUC = {roc_auc_best:.4f})')
plt.plot([0, 1], [0, 1], 'k--')
plt.xlabel('假阳性率')
plt.ylabel('真阳性率')
plt.title('ROC曲线')
plt.legend(loc='lower right')
plt.savefig('roc_curve.png')
plt.close()

# 绘制特征重要性
plt.figure(figsize=(12, 10))
top_features = feature_importance.head(15)
sns.barplot(x='Coefficient', y='Feature', data=top_features)
plt.title('逻辑回归模型 - 特征重要性(前15)')
plt.xlabel('系数')
plt.ylabel('特征')
plt.tight_layout()
plt.savefig('feature_importance.png')
plt.close()

# 绘制混淆矩阵
plt.figure(figsize=(8, 6))
sns.heatmap(confusion_matrix(y_test, y_pred_best), annot=True, fmt='d', cmap='Blues',
            xticklabels=['不续保', '续保'], yticklabels=['不续保', '续保'])
plt.xlabel('预测标签')
plt.ylabel('真实标签')
plt.title('混淆矩阵')
plt.tight_layout()
plt.savefig('confusion_matrix.png')
plt.close()

print("\n分析完成！结果已保存到当前目录。")
print("生成的图表文件:")
print("- roc_curve.png: ROC曲线")
print("- feature_importance.png: 特征重要性")
print("- confusion_matrix.png: 混淆矩阵")

# 9. 模型保存
print("\n9. 模型保存")
print("-"*50)

import joblib
joblib.dump(best_model, 'logistic_regression_model.pkl')
print("模型已保存为 'logistic_regression_model.pkl'")

# 10. 总结
print("\n10. 模型总结")
print("-"*50)
print(f"最终模型准确率: {accuracy_best:.4f}")
print(f"最终模型AUC: {roc_auc_best:.4f}")
print("\n最重要的5个特征:")
for i, row in feature_importance.head(5).iterrows():
    print(f"- {row['Feature']}: {row['Coefficient']:.4f}")

print("\n模型解释:")
print("正系数表示该特征增加续保概率，负系数表示该特征降低续保概率。")
print("系数的绝对值大小表示该特征对预测结果的影响程度。")

# 关闭输出文件
output_file.close()
sys.stdout = sys.__stdout__
print("逻辑回归模型分析完成！结果已保存到 logistic_regression_results.txt 文件中。")
```


寿险客户续保预测 - 逻辑回归模型**分析报告**  
模型概述  
我们使用逻辑回归算法对寿险客户的续保行为进行了预测建模。**模型表现优异，最终模型在测试集上达到了94.00%的准确率和0.9797的AUC值，这表明模型具有很强的预测能力**。  

数据分析  
数据集规模：1000条客户记录，**17个特征**  
目标变量分布：  
续保(Yes)：810条 (81.00%)  
不续保(No)：190条 (19.00%)  
特征类型：  
**数值型特征：年龄(age)、家庭成员数(family_members)、保费金额(premium_amount)**  
**分类型特征：性别、出生地区、投保地区、收入水平、教育水平、职业、婚姻状况、保单类型、保单期限、理赔历史**  
模型性能  
基础模型  
准确率：91.00%  
AUC：0.9685  
混淆矩阵：  
真阳性(TP)：155 (正确预测续保)  
真阴性(TN)：27 (正确预测不续保)  
假阳性(FP)：11 (错误预测续保)  
假阴性(FN)：7 (错误预测不续保)  
优化模型（网格搜索后）  
准确率：94.00% (↑3%)  
AUC：0.9797 (↑0.0112)  
最佳参数：C=1, penalty='l1', solver='liblinear'  
分类报告：  
不续保类：精确率84%，召回率84%，F1分数84%  
续保类：精确率96%，召回率96%，F1分数96%  
特征重要性分析  
最重要的5个特征（按影响力排序）：  
收入水平_低 (-7.7172)：强烈负相关，低收入客户续保概率显著降低  
年龄 (-2.6246)：负相关，年龄越大续保概率越低  
收入水平_中 (+2.5008)：正相关，中等收入客户续保概率增加  
理赔历史_是 (+2.4356)：正相关，有理赔历史的客户更倾向于续保  
职业_医生 (+2.3964)：正相关，医生职业的客户续保概率更高  
其他重要特征：  
婚姻状况_已婚 (+2.2908)：已婚客户更倾向于续保  
保单类型_平安福 (+2.2517)：购买此类保单的客户续保率高  
婚姻状况_离异 (-2.2416)：离异客户续保概率降低  
职业_律师 (+2.2183)：律师职业客户续保概率高  
收入水平_高 (+2.2060)：高收入客户续保概率增加  
**业务洞察与建议**  
1. 客户细分策略  
高风险流失群体：  

低收入客户  
年龄较大的客户  
离异客户  
保单期限为5年的客户  
高中学历客户  
高价值稳定客户：  

中高收入客户  
有理赔历史的客户  
医生、律师、工程师等专业人士  
已婚客户  
购买"平安福"等特定产品的客户  
2. 营销与续保策略  
针对高风险流失群体：  

为低收入客户提供更灵活的保费支付方案  
为年长客户设计专属续保优惠  
针对离异客户提供更具针对性的保险产品  
5年期保单到期前提前介入，提供续保激励  
针对高价值客户：  

为医生、律师等专业人士提供专属增值服务  
强化已婚客户的家庭保障概念  
对有理赔历史的客户提供更好的客户体验  
推广"平安福"等高续保率产品  
3. 产品开发建议  
针对不同收入水平客户开发差异化产品  
考虑客户年龄特点，为不同年龄段设计专属产品  
加强对理赔客户的服务质量，提高客户满意度  
针对特定职业群体（如医生、律师）开发专属产品  
**结论**  
逻辑回归模型成功地识别出了影响寿险客户续保决策的关键因素。收入水平、年龄、理赔历史、职业和婚姻状况是最具预测力的特征。通过针对这些因素制定差异化的客户管理策略，保险公司可以有效提高客户续保率，降低客户流失风险，提升业务绩效。  

模型的高准确率(94%)和AUC值(0.9797)表明，该模型可以作为客户续保预测的可靠工具，为业务决策提供数据支持。  





