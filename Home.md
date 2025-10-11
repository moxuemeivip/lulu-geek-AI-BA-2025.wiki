Welcome to the lulu-geek-AI-BA-2025 wiki!


Environment setup          

# Trae CN安装  
[TRAE IDE](https://www.trae.cn/)

File => Preferences => Extensions=>Install Python

# Python安装  
Anaconda Notes:  
Anaconda 是数据科学和 AI 领域常用的 Python/R 数据科学发行版，可类比为 “数据科学工具箱”，集成了包管理、环境管理功能及众多数据科学工具，非常适合 Python 新手。
* 一站式环境配置：预装 Python 解释器、conda 包管理器及 NumPy、Pandas 等数百个常用数据科学库，无需逐个安装依赖，开箱即可使用，避免新手常遇的库安装失败问题。  
* 隔离环境管理：支持创建独立虚拟环境，比如为 A 项目设 Python 3.7+TensorFlow 1.x 环境，为 B 项目设 Python 3.9+TensorFlow 2.x 环境，避免不同项目间库版本冲突。  
* 强大包管理：通过 conda 包管理器，可从官方仓库一键安装、更新、卸载超 8000 个预编译开源包，安装速度快，还支持自定义仓库和本地包安装。  
* 丰富工具集成：内置 Jupyter Notebook（交互式编程工具，适合数据分析展示）、Spyder（科学计算专用 IDE）等，无需额外配置即可使用。  

[安装包下载（[For example Anaconda3-2025.06-1-Windows-x86_64.exe])](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/)

打开terminal，若遇到**conda命令无法识别**的问题，大概率是Anaconda环境变量问题
设置Anaconda环境变量的解决方案：  
##### 1. 永久配置系统环境变量  
   右键点击"此电脑" → "属性" → "高级系统设置" → "环境变量"  
   在"系统变量"中找到并选择"Path" → 点击"编辑"  
   点击"新建"，分别添加以下路径：  
   - C:\luluWorkspace\anaconda3  
   - C:\luluWorkspace\anaconda3\Scripts  
   - C:\luluWorkspace\anaconda3\Library\bin  
   点击"确定"保存所有更改  
   重启Trae IDE和终端，conda命令应该就可以直接使用了  
##### 2. 在Trae IDE中直接使用Anaconda解释器  
虽然终端中的conda命令需要配置环境变量，但您可以在Trae IDE中直接指定Anaconda的Python解释器来运行Python代码：  
   打开设置（Ctrl+,）or File => Preferences =>Settings  
   搜索并找到"Python解释器"  
   点击"添加解释器..." → "系统解释器"  
   浏览并选择 C:/luluWorkspace/anaconda3/python.exe  
   确认后，Trae会自动使用这个解释器来运行您的Python代码  

遇到 CondaError: Run 'conda init' before 'conda activate' 错误。   
conda尚未初始化，所以无法直接使用 conda activate 命令。  

conda初始化  
以管理员身份运行PowerShell  
```
C:/luluWorkspace/anaconda3/Scripts/conda.exe init powershell
```

遇到了PowerShell执行策略限制的问题  
```
C:\Users\moxue\Documents\WindowsPowerShell\profile.ps1 cannot be loaded because running scripts is disabled on this system
```

需要更改PowerShell的执行策略  
运行以下命令查看当前的执行策略：  
```
Get-ExecutionPolicy -List
```
更改执行策略 运行以下命令将执行策略更改为"RemoteSigned"（这是一个较为安全的设置，允许运行本地创建的脚本，但要求从互联网下载的脚本必须经过签名）：  
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

```
Get-ExecutionPolicy -List
```

<img width="523" height="188" alt="image" src="https://github.com/user-attachments/assets/7961356d-5b2e-4d5c-a007-e924d90fbe65" /><br>

```powershell
conda --version
conda activate base
```
conda activate base successfully       
这样配置后，您就可以在任何PowerShell会话和Trae IDE中正常使用Anaconda环境了。

# Python安装包

<img width="1168" height="914" alt="image" src="https://github.com/user-attachments/assets/92094c47-b5ab-427e-beab-54e61d170c03" /><br>

使用清华镜像地址，提升下载速度：   
https://pypi.tuna.tsinghua.edu.cn/simple  

example to install pandas package  
```
pip install pandas -i https://pypi.tuna.tsinghua.edu.cn/simple
```

        
