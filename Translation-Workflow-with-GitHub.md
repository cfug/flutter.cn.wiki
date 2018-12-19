# Flutter 中文文档翻译流程

**总任务：完成 src/docs/ 目录下所有 .md 文档的翻译。**

## 项目参与总流程
1. Fork 本项目
1. 在 Issue 区认领翻译/校对
1. 完成翻译/校对
1. 发 Pull Request
1. （可选）到 [PR 区](https://github.com/cfug/flutter.cn/pulls)协助发表评论和建议

## 我是译者
### 翻译任务认领
1. 到 Issue 区通过搜索文档名称查询任务情况，无搜索结果即视为本文档可作为翻译任务认领；
1. [发布新的 Issue](https://github.com/cfug/flutter.cn/issues/new?assignees=&labels=0.+Translation+Assigned&template=translation-process-template.md&title=%5B%E7%BF%BB%E8%AF%91%5D+%E8%B7%AF%E5%BE%84%2F%E6%96%87%E4%BB%B6%E5%90%8D.md%EF%BC%88%E8%AF%B7%E5%A4%8D%E5%88%B6%E5%AE%8C%E6%95%B4%E8%B7%AF%E5%BE%84%E5%90%8D%EF%BC%8C%E5%A6%82+flutter.cn%2Fsrc%2Fdocs%2F%2A%2A%2A.md%EF%BC%89)，按照模板格式填充详细信息，[Issue 示例](https://github.com/cfug/flutter.cn/issues/2)；
1. Fork 项目，并在 Fork 之后的项目里完成认领任务的翻译，请参照下面[翻译部分的要求](https://github.com/cfug/flutter.cn/wiki/Translation-Workflow-with-GitHub#%E8%BF%9B%E8%A1%8C%E7%BF%BB%E8%AF%91)进行翻译。

### 进行翻译

本项目所有涉及英文到中文转换的部分均称为**翻译**，但不包含文档顶部的 _**元数据**_，在流程里，包含翻译、校对和二次校对（终审）。

1. 请详细阅读并按照[本翻译内容要求](https://github.com/cfug/flutter.cn/wiki/Translation-Guide)、[本文档格式要求](https://github.com/cfug/flutter.cn/wiki/Translation-Spec)以及[本中文文案排版](https://github.com/cfug/flutter.cn/wiki/Chinese-Typography-Guide)作为参考，综合以上要求对文档正文进行翻译，_**切记不要翻译文档顶部的元数据**_，如文档元数据图示中红框标记部分：[点击查看图示](https://ws1.sinaimg.cn/bmiddle/006tNbRwly1fybuwqloz8j30pm0hm0vb.jpg)
1. 参考校对者提出的评论和修改建议，及时做出修改；
1. 在确认自己翻译的内容正确并自查完成后，按照 git commit 规范进行提交，提交需要注意以下事项：
  * 请确保细粒度的提交，尽可能做到一个 commit 只作用于一个文档
  * 确保 commit message 清晰明了，推荐使用如下模板

```
[tag] title
body
```

> `tag` 指操作类型，新文件的翻译为 `Create`， 更新已有翻译为 `Update` 。`Title` 固定为操作的文件名。`body` 为本次更新说明。下面为一个 commit message 示例。

```
[Create] ABC.md
* 添加 ABC 的翻译
```

```
[Update] ABC.md
* 更正中英文排版
```

### 翻译提交（发 Pull Request）

将相关 commit 提交至自己 Fork 的 Git 仓库后，发起 Pull Request。PR 过程中注意以下事项：

1. 一次 PR 只能包含一个文件
2. PR 标题格式：
> `[翻译完成] 路径/文件名.md（请复制完整路径名，如 flutter.cn/src/docs/***.md）`，如：[PR 标题示例](https://github.com/cfug/flutter.cn/pull/4)
3. PR Message 内容格式： 

> 翻译完成 文件名.md
> 
> 完成 Issue #Issue编号

如：[PR message 内容示例](https://github.com/cfug/flutter.cn/pull/4)

## 我是校对者

### 校对任务认领
1. 直接在 Issue 区通过过滤标签[1. 等待校对](https://github.com/cfug/flutter.cn/issues?q=is%3Aopen+is%3Aissue+label%3A%221.+Waiting+for+Review%22)认领校对工作；
1. 打开希望校对的 Issue 链接，确认上方无认领校对的评论之后，在下方评论：我认领本文档校对，即可到 PR 区开始校对工作，详见下方校对部分的翻译提示。
1. Maintainers 会及时修改 Issue 的 Label，因为时间问题，请再次确保本 Issue 上方无其他志愿者认领的评论之后再开始工作。

### 进行校对
在 PR 里对译者提交的内容进行校对，以评论的方式提出即可。
