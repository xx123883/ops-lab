# Day 3 · find 与 grep

日期：2026-12-16（W1 周三）

## 今天做了什么

- `find`：按名字、类型、修改时间、大小查找
- `grep`：按关键字过滤文本，带行号、忽略大小写、反向匹配
- 查找命令位置：`which`、`type`

## 学到的命令

### find

| 用法 | 例子 |
|---|---|
| 按名字 | `find ~/lab -name "*.txt"` |
| 按类型 | `find ~/lab -type f`（文件）/ `-type d`（目录） |
| 按修改时间 | `find /etc -name "*.conf" -mtime -3`（3 天内改过） |
| 按大小 | `find / -type f -size +50M`（大于 50M） |
| 对结果执行命令 | `find /etc -name "*.conf" -exec ls -l {} \;` |

### grep

| 用法 | 例子 |
|---|---|
| 按关键字 | `grep "hello" ~/lab/a.txt` |
| 忽略大小写 | `grep -i error /var/log/messages` |
| 递归 + 行号 | `grep -rn "root" /etc` |
| 反向匹配 | `grep -v "^#" file`（排除注释行） |
| 扩展正则 | `grep -E "error|fail" file` |

### 其它

```bash
which ssh      # 命令在哪个路径
type cd        # 是别名、函数还是内置命令
```

## 踩的坑 / 注意事项

1. **`find /` 会报一堆 Permission denied** —— 加 `2>/dev/null` 把错误丢掉：`find / -name "*.conf" 2>/dev/null`
2. **`grep -r` 扫整个 `/` 会很慢** —— 限定到具体目录
3. **`-mtime -3` 的面试题常考** —— `-3` 是「3 天内」，`+3` 是「3 天前」；`-1` 是「24 小时内」
4. **`find -exec` 要以 `\;` 结尾** —— 分号前必须加反斜杠，否则 shell 会吃掉它

## 明天第一件事

vim：三种模式 + 常用编辑操作
