相关性分析  
### 一元回归，多元回归，多项式回归  
<img width="502" height="275" alt="image" src="https://github.com/user-attachments/assets/4de0a60b-6d7c-4cd3-abea-9c3580696ed1" /><br>

### Packages:  
```
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
```
<img width="450" height="457" alt="image" src="https://github.com/user-attachments/assets/877e82bb-9267-4f82-a48b-268fa728beed" /><br>


### Hands-on test:  
```Python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures

#TO DO：一元线性回归
x = np.array([5, 15, 25, 35, 45, 55]).reshape((-1, 1))
y = np.array([5, 20, 14, 32, 22, 38])

# 创建线性回归模型实例
model = LinearRegression()

# 拟合模型
model.fit(x, y)

# 获取模型参数
r_sq = model.score(x, y)
print(f"决定系数(R^2): {r_sq}")

# 获取截距和斜率
print(f"截距: {model.intercept_}")
print(f"斜率: {model.coef_}")

# 进行预测
y_pred = model.predict(x)
print(f"预测值: {y_pred}")
print("========================================================================================")

#多元线性回归
x = [[0, 1], [5, 1], [15, 2], [25, 5], [35, 11], [45, 15],
[55, 34], [60, 35]]
y = [4, 5, 20, 14, 32, 22, 38, 43]

# 将列表转换为 numpy 数组
x = np.array(x)
y = np.array(y)

# 创建线性回归模型实例
model_multi = LinearRegression()

# 拟合多元线性回归模型
model_multi.fit(x, y)

# 获取模型的决定系数(R^2)
r_sq_multi = model_multi.score(x, y)
print(f"多元线性回归决定系数(R^2): {r_sq_multi}")

# 获取截距和斜率
print(f"多元线性回归截距: {model_multi.intercept_}")
print(f"多元线性回归斜率: {model_multi.coef_}")

# 进行预测
y_pred_multi = model_multi.predict(x)
print(f"多元线性回归预测值: {y_pred_multi}")
print("========================================================================================")

#多项式回归
x = np.array([5, 15, 25, 35, 45, 55]).reshape((-1, 1))
y = np.array([15, 11, 2, 8, 25, 32])

# 构造多项式特征，包括x的0,1, 2阶特征
poly = PolynomialFeatures(degree=2, include_bias=True)
x_poly = poly.fit_transform(x)

# 创建线性回归模型实例
model_poly = LinearRegression()

# 拟合多项式回归模型
model_poly.fit(x_poly, y)

# 获取模型的决定系数(R^2)
r_sq_poly = model_poly.score(x_poly, y)
print(f"多项式回归决定系数(R^2): {r_sq_poly}")

# 获取截距和斜率
print(f"多项式回归截距: {model_poly.intercept_}")
print(f"多项式回归斜率: {model_poly.coef_}")

# 进行预测
y_pred_poly = model_poly.predict(x_poly)
print(f"多项式回归预测值: {y_pred_poly}")

```

### Result:  
```
决定系数(R^2): 0.715875613747954
截距: 5.633333333333329
斜率: [0.54]
预测值: [ 8.33333333 13.73333333 19.13333333 24.53333333 29.93333333 35.33333333]
========================================================================================
多元线性回归决定系数(R^2): 0.8615939258756775
多元线性回归截距: 5.52257927519819
多元线性回归斜率: [0.44706965 0.25502548]
多元线性回归预测值: [ 5.77760476  8.012953   12.73867497 17.9744479  23.97529728 29.4660957
 38.78227633 41.27265006]
========================================================================================
多项式回归决定系数(R^2): 0.8908516262498565
多项式回归截距: 21.37232142857144
多项式回归斜率: [ 0.         -1.32357143  0.02839286]
多项式回归预测值: [15.46428571  7.90714286  6.02857143  9.82857143 19.30714286 34.46428571]
```