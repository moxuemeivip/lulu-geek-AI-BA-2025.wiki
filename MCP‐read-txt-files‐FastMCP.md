[FastMCP ](https://gofastmcp.com/getting-started/welcome)  

````Python
from fastmcp import FastMCP

mcp = FastMCP("Demo 🚀")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
````

Code in Path CASE-MCP-SDK  

# Prerequisites
### 1.Install MCP
pip install mcp -i [ https://pypi.tuna.tsinghua.edu.cn/simple](https://pypi.tuna.tsinghua.edu.cn/simple)

### 2.Install Node.JS
[Visit the official Node.js website to download](https://nodejs.org/en/download/) 

After installation is complete, verify it by opening Command Prompt or PowerShell and typing:  
```
node -v
npm -v
```

why **Node.js** might be involved when you're starting a **local service using Python**, and also give you a solid foundation in Python programming.

---

#### 🧩 Why Node.js Might Be Required

Even though you're using **Python**, some Python-based tools or frameworks (especially for web development or frontend-related tasks) **internally depend on Node.js**. Here are a few common reasons:

1. **Frontend Tooling**:
   - If your Python service includes a **web interface** (like using https://streamlit.io/, https://plotly.com/dash/, or [Jupyter Notebook extensions]), it might use JavaScript libraries for rendering.
   - These libraries often require **Node.js** to build or serve frontend assets (like React, Vue, etc.).

2. **Package Management**:
   - Some Python tools use **Node.js-based tools** like `npm` or `yarn` to manage frontend dependencies.

3. **Bundling or Transpiling**:
   - If your Python app includes custom JavaScript or TypeScript code, Node.js is needed to **compile** or **bundle** that code.

4. **Hybrid Frameworks**:
   - Frameworks like **Anvil**, **Voila**, or **JupyterLab extensions** may use Node.js for building UI components.

So, even though your main code is in Python, the **UI or frontend part** might rely on Node.js.

---

#### 🐍 Python Basics for Beginners

Here’s a quick overview to get you started with Python:

##### 1. **Hello World**
```python
print("Hello, world!")
```

##### 2. **Variables**
```python
name = "Lulu"
age = 30
```

##### 3. **Functions**
```python
def greet(user):
    print(f"Hello, {user}!")

greet("Lulu")
```

##### 4. **Conditional Statements**
```python
if age > 18:
    print("You're an adult.")
else:
    print("You're a minor.")
```

##### 5. **Loops**
```python
for i in range(5):
    print(i)
```

##### 6. **Working with Lists**
```python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```

##### 7. **Creating a Simple Local Service (Web App)**
Using **Flask**, a lightweight Python web framework:
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Flask!"

if __name__ == '__main__':
    app.run(debug=True)
```

Run this with:
```bash
python app.py
```
Then visit `http://localhost:5000` in your browser.

---

### 3.Upgrade typer to supported(latest) version

Run command get error:  
```
mcp dev txt_counter.py

"RuntimeError: Type not yet supported: str | None"
```

To check environmnet versions:
```
python --version
```

```
pip show mcp
```

```
pip show typer
```
发现问题的根源：typer库版本过旧（0.9.0），不支持Python 3.13.5中的联合类型语法。让我尝试升级typer库到最新版本。  

```
pip install --upgrade typer
```

Run MCP command again:  
```
mcp dev txt_counter.py
```
<img width="905" height="164" alt="image" src="https://github.com/user-attachments/assets/47d12958-cb59-4d50-9b8b-a2bda16cc669" /><br>

### 4.Install uv to support the uv command

```
when try to connect from MCP, get following error:  
STDIO transport: command=uv, args=run,--with,mcp,mcp,run,txt_counter.py  
Created client transport  
Created server transport  
Error from MCP server: Error: spawn uv ENOENT  
```

pip install uv -i [ https://pypi.tuna.tsinghua.edu.cn/simple](https://pypi.tuna.tsinghua.edu.cn/simple)

uv --version


<img width="655" height="1067" alt="image" src="https://github.com/user-attachments/assets/fe0b9df6-d0b9-4d3a-bdc7-d23c96f0b112" /><br>


# Create a new tool for content reading

Prompt to TRAE:  
```
`/txt_counter.py` 修改文件, 新增一个MCP tool, 读取某个.txt文件的内容, 传入参数txt的文件名
```

Agent thinking:  
<img width="700" height="252" alt="image" src="https://github.com/user-attachments/assets/5ae4e746-0e74-4947-8eed-ae7305904fa6" /><br>


```Python
@mcp.tool()
def read_txt_file(file_name: str) -> str:
    """读取指定 .txt 文件的内容
    
    参数:
        file_name: txt 文件的文件名（包含扩展名）
    
    返回:
        文件的内容字符串
    """
    # 获取桌面路径
    desktop_path = Path(os.path.expanduser("~/OneDrive - Microsoft/Desktop"))
    
    # 构建完整的文件路径
    file_path = desktop_path / file_name
    
    # 检查文件是否存在
    if not file_path.exists():
        return f"错误: 文件 '{file_name}' 不存在于桌面目录中。"
    
    # 检查文件是否为 .txt 文件
    if file_path.suffix.lower() != '.txt':
        return f"错误: '{file_name}' 不是一个 .txt 文件。"
    
    try:
        # 读取文件内容
        with open(file_path, 'r', encoding='utf-8') as file:
            content = file.read()
        
        return f"文件 '{file_name}' 的内容：\n{content}"
    except Exception as e:
        return f"读取文件时发生错误: {str(e)}"
```

```
mcp dev txt_counter.py
```

```
Starting MCP inspector...
⚙️ Proxy server listening on localhost:6277
🔑 Session token: 623cffc42f56f94c3c583ed15ae778fad4736331aab9eb02f7681ddee6833c6c
   Use this token to authenticate requests or set DANGEROUSLY_OMIT_AUTH=true to disable auth

🚀 MCP Inspector is up and running at:
   http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=623cffc42f56f94c3c583ed15ae778fad4736331aab9eb02f7681ddee6833c6c

🌐 Opening browser...
New STDIO connection request
Query parameters: {"command":"uv","args":"run --with mcp mcp run txt_counter.py","env":"xxx","transportType":"stdio"}
STDIO transport: command=C:\Users\xuemeimo\AppData\Local\anaconda3\Scripts\uv.exe, args=run,--with,mcp,mcp,run,txt_counter.py   
Created client transport
Created server transport
Received POST message for sessionId 4a9d90be-0384-4f58-a6b9-62d289a245da
Received POST message for sessionId 4a9d90be-0384-4f58-a6b9-62d289a245da
```

decode "env":"xxx" with user friendly with following:    
Here’s a more **human-friendly translation** of the JSON environment variables you provided. These are mostly Windows system paths and settings related to your user account (`xuemeimo`) and installed software:

---

#### 🧭 User Environment Summary

#### 🏠 User Info
- **Username**: `xuemeimo`
- **User Profile Folder**: `C:\Users\xuemeimo`
- **Home Drive**: `C:`
- **Home Path**: `\Users\xuemeimo`

##### 📁 App Data Locations
- **Roaming AppData**: `C:\Users\xuemeimo\AppData\Roaming`
- **Local AppData**: `C:\Users\xuemeimo\AppData\Local`
- **Temporary Files Folder**: `C:\Users\xuemeimo\AppData\Local\Temp`

##### 🧠 System Info
- **System Drive**: `C:`
- **System Root**: `C:\WINDOWS`
- **Processor Architecture**: `AMD64` (64-bit)

##### 🧰 Program Files
- **Program Files Folder**: `C:\Program Files`

##### 🛠️ PATH Environment Variable
This is a list of folders where Windows looks for executable programs. It includes:

- **Node.js-related paths**:
  - `C:\Program Files\nodejs`
  - Various `node_modules\.bin` folders (used by npm)
  - Trae CN SDK paths (likely for internal development tools)

- **Anaconda (Python distribution)**:
  - `C:\Users\xuemeimo\AppData\Local\anaconda3`
  - Subfolders for libraries, scripts, and binaries

- **PowerShell**:
  - `C:\Program Files\PowerShell\7`

- **Windows system folders**:
  - `C:\WINDOWS\system32`
  - `C:\WINDOWS`
  - `C:\WINDOWS\System32\Wbem`
  - `C:\WINDOWS\System32\WindowsPowerShell\v1.0`
  - `C:\WINDOWS\System32\OpenSSH`

- **Other tools**:
  - SQL Server
  - Microsoft Network Monitor
  - .NET SDK
  - Git
  - MySQL Shell
  - Trae CN programs

---

#### 🔍 What This Means

This setup shows that your system is configured for:
- **Python development** using Anaconda
- **Node.js development** (likely for frontend or hybrid apps)
- **Trae CN SDKs** (possibly internal tools)
- **PowerShell scripting**
- **Database tools** like SQL Server and MySQL

---

# MCP Inspector -->Tools

<img width="789" height="476" alt="image" src="https://github.com/user-attachments/assets/c001f2ad-d132-4eab-81ba-86a4657b5153" /><br>
<img width="481" height="656" alt="image" src="https://github.com/user-attachments/assets/99f4fe14-42fa-4a19-8dff-69fa37d06406" /><br>
<img width="768" height="656" alt="image" src="https://github.com/user-attachments/assets/47abaf1d-fdd1-4fa2-a010-5a5d1d4667ad" /><br>
<img width="648" height="724" alt="image" src="https://github.com/user-attachments/assets/29f3d57a-ebcd-4051-a2db-e2bb1ba9130e" /><br>
<img width="777" height="670" alt="image" src="https://github.com/user-attachments/assets/22d89e21-2833-4830-b12e-f8957b141b47" /><br>

<img width="652" height="305" alt="image" src="https://github.com/user-attachments/assets/c6ca128c-8c53-48d2-a979-c3a5cddc6fbb" /><br>











