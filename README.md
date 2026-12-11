# handoff-pack

本地命令行小工具：把已经导出的跨编程助手会话记录（按轮次排好的用户输入和助手回复）整理成一份 Markdown 交接包，方便从 Codex 换到 Claude Code、Cursor 或别的编程助手接着做。生成的 Markdown 可用 MarkText 打开验收。

## 当前状态

仓库已建立，目前只有本 README、MIT 许可证和 Python 忽略规则。第一版命令还没有写。

## 第一版范围

- 全程离线。只读会话导出文件，只生成交接包。不启动任何助手，不往会话里注入内容，也不上传。
- 打包不用模型，按固定规则来。
- 开头写明这段内容是历史记录，不是新指令，并注明来源助手、目标助手和工作目录。
- 第 1 轮的用户需求会保留。
- 从交接那一轮往前倒着装最近几轮。用户输入截断时留开头，助手回复截断时留结尾，这样结论不会丢。
- 中间省略的轮次每轮只留一行索引，写明省略了哪几轮。
- 整份控制在一个字节上限内，默认 16000 字节，可以改。
- 另有一个检查命令，核对交接包有没有超上限、有没有漏掉第 1 轮、有没有把疑似密钥或 Token 原样带进去。
- 用 Python 标准库实现，不引入第三方依赖。
- 这套规则借鉴 [BytePioneer-AI/codex-host](https://github.com/BytePioneer-AI/codex-host) 的交接文档，但不依赖它，也不需要安装它。

## 计划中的用法

```bash
python handoff_pack.py build fixtures/session.json --to claude-code --out handoff.md
python handoff_pack.py check handoff.md
```

`check` 报告体积、是否保留了第 1 轮、有没有疑似密钥。检查不通过时以非零状态退出。

## 最小验收

先准备一份很小的夹具会话，用 JSON 列出 8 到 10 轮对话，其中一轮故意写得很长，再放一条明显是假的示例密钥，比如 `sk-EXAMPLE0000`。

1. 用 `build` 生成交接包，用 MarkText 打开看结构。
2. 用 `check` 看体积、第 1 轮和疑似密钥的报告。
3. 把上限临时调小，确认中间轮次变成了索引行。

## 许可

MIT
