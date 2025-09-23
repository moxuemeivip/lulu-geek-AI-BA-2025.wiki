[Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)  
[What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/getting-started/intro)  

demo.txt file content:  
```
hello world
```

## Local MCP source file with Python  
file_server.py    
```Python
"""
MCP Server for File Operations (Read/Write)
Protocol:
- To read a file:
  {"method": "read", "path": "file_path.txt"}
- To write a file:
  {"method": "write", "path": "file_path.txt", "content": "text to write"}
Response:
- Success: {"status": "success", "content": "file content"} (for read)
- Error: {"status": "error", "message": "error details"}
"""


import json
import sys

def read_file(path):
    try:
        with open(path, 'r') as f:
            return {"status": "success", "content": f.read()}
    except Exception as e:
        return {"status": "error", "message": str(e)}

def write_file(path, content):
    try:
        with open(path, 'w') as f:
            f.write(content)
            return {"status": "success"}
    except Exception as e:
        return {"status": "error", "message": str(e)}

# MCP 协议交互逻辑
if __name__ == "__main__":
    for line in sys.stdin:
        try:
            request = json.loads(line.strip())
            if request["method"] == "read":
                response = read_file(request["path"])
            elif request["method"] == "write":
                response = write_file(request["path"], request["content"])
            else:
                response = {"status": "error", "message": "Unknown method"}
            print(json.dumps(response), flush=True)
        except Exception as e:
            print(json.dumps({"status": "error", "message": str(e)}), flush=True)
```

Did not manually updated the IDE MCP settings(MCP 配置文件), but if requires it should be like following:   
```
{
  "mcpServers": {
    "file-server": {
      "command": "python",
      "args": [
        "file_server.py"
      ]
    }
  }
}
```

## Prompt in TRAE CN without MCP 
```
读取 demo.txt
```

It will try to read file without MCP:    

          
我来帮你读取 demo.txt 文件的内容。首先让我查看一下当前目录的结构，然后读取该文件。
        
            
toolName: view_folder
            
status: success
          
c:\GeekLearning\CASE-文件读写MCP
          
很好！我看到 demo.txt 文件确实存在。现在让我读取这个文件的内容：
        
            
toolName: view_files
            
status: success
          
            
filePath: c:\GeekLearning\CASE-文件读写MCP\demo.txt
          
我已经成功读取了 demo.txt 文件的内容。文件内容如下：

**demo.txt 内容：**
```
hello world
```

该文件包含一行文本："hello world"。文件位于 <mcfile name="demo.txt" path="c:\GeekLearning\CASE-文件读写MCP\demo.txt"></mcfile> 路径下。
        
## Prompt in TRAE CN with MCP for read file
```
通过MCP协议读取demo.txt
```

我看到你有一个 `file_server.py` 文件，其中包含一个 `read_file` 函数。让我先查看这个文件的内容，了解当前的实现：  

file_server.py  

很好！我看到你已经有一个完整的MCP（Model Context Protocol）服务器实现。这个文件服务器支持通过JSON协议读取和写入文件。  

现在让我通过MCP协议来读取demo.txt文件。我需要创建一个符合MCP协议的JSON请求并通过标准输入发送给服务器： 
 
```PowerShell
$json = '{"method": "read", "path": "demo.txt"}'; echo $json | python file_server.py 
```
完美！我已经成功通过MCP协议读取了demo.txt文件。以下是执行结果： 


MCP协议请求：
```JSON
{"method": "read", "path": "demo.txt"}
```
MCP协议响应：  
```JSON
{"status": "success", "content": "hello world"}
```
读取结果：
- 状态：成功 ( "status": "success" )
- 内容： "hello world"  
你的MCP文件服务器工作正常！它成功接收了JSON格式的读取请求，处理了文件读取操作，并返回了包含文件内容的成功响应。MCP协议的设计允许通过标准输入/输出进行进程间通信，非常适合模型和工具之间的交互。

## Prompt in TRAE CN with MCP for Write file
```
通过MCP协议向demo.txt文件中插入一行新内容'Inserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN'
```

我来通过MCP协议向demo.txt文件中插入新内容。首先让我查看当前demo.txt的内容，然后使用MCP的write方法添加新内容。  

demo.txt  

现在我将通过MCP协议向demo.txt文件中插入新内容。我需要先读取当前内容，然后添加新行，最后写入文件：  
```PowerShell
$currentContent = python -c "import json; print(json.dumps({'method': 'read', 'path': 'demo.txt'}))" | python file_server.py | python -c "import json, sys; result = json.load(sys.stdin); print(result.get('content', ''))" 
```

让我使用更简单的方法来构建新的内容并写入文件：
```PowerShell
$newContent = "hello world`r`nInserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN"; $json = '{"method": "write", "path": "demo.txt", "content": "' + $newContent + '"}'; echo $json | python file_server.py 
```

我看到JSON格式有问题。让我使用更可靠的方法来构建JSON请求：
```
$jsonContent = @{
    method = 'write'
    path = 'demo.txt'
    content = 'hello world`r`nInserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN'
} | ConvertTo-Json -Compress; echo $jsonContent | python file_server.py 
```
太好了！写入操作成功了。  

### 以下是操作详情：

#### MCP协议操作结果
写入请求：  
``` 
{
  "method": "write",
  "path": "demo.txt",
  "content": "hello world\r\nInserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN"
}
```

写入响应：  
```
{"status": "success"}
```
验证读取：  
```
{"status": "success", "content": "hello world\r\nInserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN"}
```
#### 最终文件内容
demo.txt文件现在包含两行内容：  
1.    原有的内容： hello world
1.    新插入的内容： Inserted by Lulu with MCP at 9/23/2025 11:30 am, tool is TRAE CN  
MCP协议成功完成了文件写入操作！你的 `file_server.py` 文件服务器工作正常，能够正确处理读取和写入请求







