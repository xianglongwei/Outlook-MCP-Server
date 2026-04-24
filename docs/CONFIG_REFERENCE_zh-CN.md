# 配置参考文档

配置文件位置：

- [`src/config/config.properties`](../src/config/config.properties)

本项目所有运行参数都从这个文件读取。下面是各配置项的含义、建议值和常见使用场景。

## 1. 邮箱相关

### `shared_mailbox_email`

含义：

- 共享邮箱的 SMTP 地址

建议：

- 不使用共享邮箱时留空
- 使用共享邮箱时填写完整邮箱地址，例如 `team-mailbox@yourcompany.com`

### `shared_mailbox_name`

含义：

- 在结果中展示的共享邮箱名称

建议：

- 可以写成人类可读名称，例如 `Finance Shared Mailbox`

## 2. 保留期说明

### `personal_retention_months`

含义：

- 个人邮箱的保留期说明，仅用于返回结果展示

### `shared_retention_months`

含义：

- 共享邮箱的保留期说明，仅用于返回结果展示

说明：

- 这两个值不会真正影响搜索范围
- 只是让结果更贴近你们公司的邮箱保留规则

## 3. 搜索结果控制

### `max_search_results`

含义：

- 搜索时最多返回多少封邮件

建议：

- 日常分析：`20` 到 `100`
- 如果给大模型做总结，建议不要设得过大

### `max_search_body_chars`

含义：

- 搜索阶段用于匹配正文时，最多读取多少正文字符

建议：

- 默认值通常够用
- 如果正文都很长且机器性能一般，可以适当减小

### `max_body_chars`

含义：

- 返回结果里最多保留多少正文字符

规则：

- `0` 表示不截断
- 大于 `0` 表示超出部分截断

建议：

- 如果你主要做完整上下文分析，可以保持 `0`
- 如果你更关心速度和 token 成本，可以改成 `2000` 或 `5000`

## 4. 搜索范围

### `include_sent_items`

含义：

- 是否包含已发送邮件

建议：

- 查完整沟通链路时建议开启

### `include_deleted_items`

含义：

- 是否包含已删除邮件

建议：

- 默认关闭更安全
- 只有确实需要追溯误删邮件时再打开

### `search_all_folders`

含义：

- 是否递归搜索所有文件夹，而不是只搜收件箱相关位置

建议：

- 默认 `false`
- 只有确认目标邮件可能在自定义归档目录里时再改成 `true`

原因：

- 范围越大，搜索耗时和结果噪声通常越高

### `use_folder_traversal`

含义：

- 是否使用文件夹遍历方式处理某些 Outlook 目录访问场景

建议：

- 一般保持默认
- 只有在根目录访问有问题时再尝试切换

## 5. 性能与稳定性

### `connection_timeout_minutes`

含义：

- Outlook 连接超时时间

建议：

- 常规办公环境使用默认值即可
- 机器慢、Outlook 启动慢时可适当调大

### `max_retry_attempts`

含义：

- 失败后的重试次数

建议：

- 默认值通常够用

### `batch_processing_size`

含义：

- 批量处理结果时每批处理多少项

建议：

- 不清楚时保持默认
- 如果搜索结果很多且机器吃紧，可以适当调小

## 6. 安全与输出格式

### `use_extended_mapi_login`

含义：

- 尝试使用 Extended MAPI 登录路径

作用：

- 在部分环境下可能减少 Outlook 安全提示或连接异常

建议：

- 默认开启
- 如果你们公司环境有特殊兼容问题，再考虑调整

### `include_timestamps`

含义：

- 是否在格式化结果里包含时间戳

建议：

- 建议开启，方便让 OpenCode 按时间线分析

### `clean_html_content`

含义：

- 是否清理邮件正文中的 HTML 内容

建议：

- 建议开启，能减少模型看到的噪声

## 7. 一套适合公司环境的推荐配置

如果你主要想在 OpenCode 中稳定使用，建议先从这组配置开始：

```properties
shared_mailbox_email=
shared_mailbox_name=Shared Mailbox
personal_retention_months=6
shared_retention_months=12
max_search_results=50
max_search_body_chars=500
max_body_chars=0
include_sent_items=true
include_deleted_items=false
connection_timeout_minutes=10
max_retry_attempts=3
batch_processing_size=10
analyze_importance_levels=true
search_all_folders=false
use_folder_traversal=false
use_extended_mapi_login=true
include_timestamps=true
clean_html_content=true
```

等你确认个人邮箱可用以后，再补共享邮箱地址。

## 8. 两套常见场景模板

### 场景 A：只搜个人邮箱，稳定优先

```properties
shared_mailbox_email=
max_search_results=30
max_body_chars=3000
search_all_folders=false
include_deleted_items=false
```

### 场景 B：要查完整问题线程，内容优先

```properties
shared_mailbox_email=team-mailbox@yourcompany.com
max_search_results=80
max_body_chars=0
search_all_folders=true
include_sent_items=true
```

## 9. 修改配置后的生效方式

修改 `config.properties` 后，建议：

1. 关闭当前运行中的 MCP Server
2. 重新启动 `python outlook_mcp.py`
3. 再次执行 `check_mailbox_access`

这样可以确保新配置已经重新加载。
