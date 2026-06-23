Translator Bot 主仓库：https://github.com/cfug/translator_bot

> [!WARNING] 
> 目前处于 Beta 阶段，
> 如果遇到任何相关问题，请 [发起一个 issue](https://github.com/cfug/translator_bot/issues)。

## 何时使用

在时间允许的情况下，文档应该总是以手动翻译保证质量为优先，  
但作为社区维护，以下实际情况可以用 AI 来作为基础翻译：

- 存在长时间未处理的 [翻译任务][]。
- 紧急翻译或补充翻译整篇文档。
- ......

## 如何使用

通过在对应的 [翻译任务][] issue 中评论以下指定的命令来调用：

```bash
# /translator-bot 仓库中文件的位置
/translator-bot ./sites/docs/src/content/xxx/xxx.md
```

等待 Translator Bot 翻译完成后创建 PR，
维护者需要审查基础格式是否存在问题。

Bot 会默认在文档顶部元数据的添加 AI 翻译提示标识，  
但如果遇到以下情况，Bot 不会添加 AI 翻译提示：
- 整篇文档都是内嵌的内容（没有顶部元数据位置）
- 对已翻译过的文档进行补充翻译（文档中存在中文）

这时就需要维护者自行判定是否需要添加 AI 翻译提示给用户：
```markdown
---
title: xxx
description: xxx
ai-translated: true
---
```

> 评论命令调用示例：https://github.com/cfug/flutter.cn/issues/1534#issuecomment-2912225454  
> 翻译后的 PR 示例：https://github.com/cfug/flutter.cn/pull/1569  


[翻译任务]: https://github.com/cfug/flutter.cn/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Status%3A%20%E5%BE%85%E7%BF%BB%E8%AF%91%22