# Outlook MCP Server 在 OpenCode 中的使用说明

本文档面向下面这种场景：

- 操作系统是 Windows 10 / Windows 11
- 安装的是经典版 Outlook Desktop
- Outlook 里已经登录了公司邮箱
- 需要在 OpenCode 中通过 MCP 调用邮箱搜索能力

## 一、适用范围

这个项目适合经典 Outlook Desktop，不适合新版 Outlook 应用或纯网页版 Outlook。

如果你不确定自己装的是哪一个：

- 能在开始菜单里看到 `Outlook (classic)` 或界面明显是老版桌面程序，通常可以用
- 如果是微软近年的 `new Outlook`，通常不建议使用这个项目

## 二、准备条件

开始前请确认：

- 已安装 Python 3.8 或更高版本
- Outlook 能正常打开公司邮箱
- 共享邮箱如果要搜，已经提前挂载到 Outlook 中
- 当前 Windows 账号对邮箱有访问权限

## 三、安装步骤

### 1. 克隆仓库

```powershell
git clone https://github.com/<your-account>/Outlook-MCP-Server.git
cd Outlook-MCP-Server
```

### 2. 安装依赖

```powershell
python -m pip install -r requirements.txt
```

如果你想隔离环境，也可以这样做：

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

### 3. 修改配置文件

编辑 [`src/config/config.properties`](../src/config/config.properties)：

```properties
shared_mailbox_email=team-mailbox@yourcompany.com
shared_mailbox_name=Team Mailbox
max_search_results=50
max_body_chars=0
search_all_folders=false
```

如果你只搜自己的邮箱，可以把 `shared_mailbox_email` 留空。

### 4. 先启动 Outlook

建议手动打开 Outlook，等邮箱同步完成以后再启动 MCP 服务。

### 5. 运行自检

```powershell
python tests/test_connection.py
```

### 6. 启动服务

```powershell
python outlook_mcp.py
```

看到服务启动信息后，说明可以给 MCP 客户端接入了。

## 四、OpenCode 配置方法

OpenCode 支持通过本地命令启动 MCP Server。  
如果你本机已经装了 `uv`，更推荐直接这样写：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "outlook_local": {
      "type": "local",
      "command": [
        "uv",
        "run",
        "--with",
        "mcp>=1.0.0",
        "--with",
        "pywin32>=306",
        "python",
        "D:\\tools\\Outlook-MCP-Server\\outlook_mcp.py"
      ],
      "enabled": true
    }
  }
}
```

这样配置后，OpenCode 会按这个命令自动拉起 MCP server，一般不需要你手动再执行一次 `python outlook_mcp.py`。

如果你不用 `uv`，而是想固定使用自己的虚拟环境，也可以这样配置：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "outlook_local": {
      "type": "local",
      "command": [
        "D:\\tools\\Outlook-MCP-Server\\.venv\\Scripts\\python.exe",
        "D:\\tools\\Outlook-MCP-Server\\outlook_mcp.py"
      ],
      "enabled": true
    }
  }
}
```

## 五、建议的首次验证流程

推荐按下面顺序验证：

1. 手动打开 Outlook
2. 运行 `python tests/test_connection.py`
3. 在 OpenCode 中加载你配置好的 MCP
4. 在 OpenCode 中确认 MCP server 已加载
5. 先调用 `check_mailbox_access`
6. 再调用 `get_email_chain`

如果 `check_mailbox_access` 都没通过，不要直接跳到复杂搜索。

如果 MCP 没有正常启动，再回到终端里手动执行 `python outlook_mcp.py` 排错。

## 六、工具说明

### `check_mailbox_access`

作用：

- 检查 Outlook 是否可连通
- 检查个人邮箱是否可读
- 检查共享邮箱是否可读

适合用于：

- 首次部署验证
- 排查 Outlook 没打开、权限不对、共享邮箱没挂载等问题

### `get_email_chain`

作用：

- 在主题和正文里按“精确短语”搜索
- 返回完整邮件链，适合给大模型做上下文分析

参数：

- `search_text`：必填，搜索短语
- `include_personal`：是否搜个人邮箱
- `include_shared`：是否搜共享邮箱

示例：

```json
{
  "tool": "get_email_chain",
  "arguments": {
    "search_text": "server error 500",
    "include_personal": true,
    "include_shared": true
  }
}
```

## 七、公司环境里的常见问题

### 1. 启动后提示 Outlook 连接失败

优先检查：

- 你是不是开的经典 Outlook Desktop
- Outlook 是否已经打开
- 邮箱是否已经同步完成
- 当前 Windows 用户是否就是平时用 Outlook 的那个用户

### 2. 弹出 Outlook 安全确认框

这类项目走的是本地 Outlook COM 接口，在某些公司环境里会触发安全提示。一般需要：

- 手动点允许
- 使用期间保持 Outlook 打开

### 3. 共享邮箱搜不到

优先检查：

- 共享邮箱是否已经显示在 Outlook 左侧目录树里
- `shared_mailbox_email` 是否写对
- 你的 Outlook 账号是否对共享邮箱有权限

### 4. 搜索结果为空

建议依次排查：

- 换一个更具体的搜索短语
- 先只搜个人邮箱
- 把 `max_search_results` 调大一点
- 确认 Outlook 已完成同步和索引

## 八、给 OpenCode 使用时的建议

如果你打算让 OpenCode 帮你分析邮件，建议提示词写得更明确，例如：

- “先检查邮箱连接状态，再搜索包含 `合同编号 A12345` 的邮件链，并给我按时间线整理”
- “只搜索个人邮箱，不搜共享邮箱，找出主题或正文包含 `付款失败` 的线程”
- “搜索 `服务器告警 500`，只返回最近相关会话，并总结处理结论”

## 九、推荐目录结构

如果你准备长期使用，推荐放在固定目录，例如：

```text
D:\tools\Outlook-MCP-Server
```

这样 OpenCode 配置中的路径更稳定，不容易失效。
