支持运行 SQL 查询、分析业务数据，并自动生成业务洞察备忘录  
[modelscope SQLite MCP](https://modelscope.cn/mcp/servers/@modelcontextprotocol/sqlite)  

```Python
    llm_cfg = {
        # 使用 DashScope 提供的模型服务：
        'model': 'qwen3-max',
        'model_server': 'dashscope',
        'api_key': 'sk-xxx',
        'generate_cfg': {
            'top_p': 0.8
        }
    }
  system = ('你扮演一个数据库助手，你具有查询数据库的能力')
```

```Python
    tools = [{
        "mcpServers": {
            "sqlite" : {
                "command": "uvx",
                "args": [
                    "mcp-server-sqlite",
                    "--db-path",
                    "test.db"
                ]
            }
        }
    }]
```

```Python
    bot = Assistant(
        llm=llm_cfg,
        name='数据库助手',
        description='数据库查询',
        system_message=system,
        function_list=tools,
    )
```

结果：  
<img width="1041" height="166" alt="image" src="https://github.com/user-attachments/assets/cbed8897-3df2-42b1-b626-a5a89c184912" /><br>

<img width="405" height="744" alt="image" src="https://github.com/user-attachments/assets/144add44-29d3-49d6-98ff-87f8e8921d77" /><br>


<img width="431" height="326" alt="image" src="https://github.com/user-attachments/assets/8c5da625-85c5-4b38-abc5-2bc2abebd6cb" /><br>

<img width="1045" height="293" alt="image" src="https://github.com/user-attachments/assets/c88ef558-2ed9-4b66-a993-1c73090f2d54" /><br>
<img width="429" height="290" alt="image" src="https://github.com/user-attachments/assets/e988570e-1bb6-4717-99cb-2559576239c4" /><br>

<img width="594" height="280" alt="image" src="https://github.com/user-attachments/assets/3d3b50f0-29f4-46c1-9725-9be7bb9c8072" /><br>
<img width="393" height="251" alt="image" src="https://github.com/user-attachments/assets/1656bd0a-5ed9-410a-b090-7f8d525d3bce" /><br>

<img width="548" height="265" alt="image" src="https://github.com/user-attachments/assets/b612a0a4-8744-4570-9b6b-af2a24f5415b" /><br>
<img width="1184" height="550" alt="image" src="https://github.com/user-attachments/assets/600f7af7-bbac-486b-b5a2-a276d67998b2" /><br>
<img width="415" height="387" alt="image" src="https://github.com/user-attachments/assets/6608725a-430c-473b-b7fc-4c26bd9647fe" /><br>

<img width="813" height="417" alt="image" src="https://github.com/user-attachments/assets/a94f50be-5d2f-49ed-b8a3-25a231cfc72d" /><br>
<img width="535" height="393" alt="image" src="https://github.com/user-attachments/assets/dd523f7f-2bfd-4817-88f3-e5b31142dbd1" /><br>





















