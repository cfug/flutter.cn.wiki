# Flutter 中文文档翻译流程

**总任务：完成 docs/ 目录下所有 .md 文档的翻译。**

## 项目参与总流程
1. Fork 本项目
1. 在 Issue 区认领翻译/校对/二次校对
1. 完成翻译/校对/二次校对
1. 发 Pull Request
1. （可选）到 [PR 区](https://github.com/cfug/flutter.cn/pulls)协助发表评论和建议

## 翻译参与总流程

* 认领
* 翻译
* 校对
* 二次校对终审
* 提交

### 认领
#### 翻译认领
1. 到 Issue 区通过搜索文档名称，无搜索结果即视为本文档可作为翻译任务认领；
1. [发布新的 Issue](https://github.com/cfug/flutter.cn/issues/new?assignees=&labels=0.+Translation+Assigned&template=translation-process-template.md&title=%5B%E7%BF%BB%E8%AF%91%5D+%E8%B7%AF%E5%BE%84%2F%E6%96%87%E4%BB%B6%E5%90%8D.md%EF%BC%88%E8%AF%B7%E5%A4%8D%E5%88%B6%E5%AE%8C%E6%95%B4%E8%B7%AF%E5%BE%84%E5%90%8D%EF%BC%8C%E5%A6%82+flutter.cn%2Fsrc%2Fdocs%2F%2A%2A%2A.md%EF%BC%89)，按照模板格式填充详细信息，[Issue 示例](https://github.com/cfug/flutter.cn/issues/2)；
1. Fork 项目，并在 Fork 之后的项目里完成认领任务的翻译，请参照下面翻译部分的要求进行翻译。

#### 校对/二次校对任务认领
1. 直接在 Issue 区通过过滤标签[1. 等待校对](https://github.com/cfug/flutter.cn/issues?q=is%3Aopen+is%3Aissue+label%3A%221.+Waiting+for+Review%22)认领校对工作，或过滤标签[2.1 校对者1完成校对](https://github.com/cfug/flutter.cn/issues?q=is%3Aopen+is%3Aissue+label%3A%222.1+Reviewer+1+Completed%22)来认领二次校对任务。
1. 打开希望校对/二次校对的 Issue 链接，确认上方无认领校对的评论之后，在下方评论：我认领本文档校对/二次校对，即可到 PR 区开始校对工作，详见下方校对部分的翻译提示。
1. Maintainers 会及时修改 Issue 的 Label，因为时间问题，请再次确保本 Issue 上方无其他志愿者认领的评论之后再开始工作。

### 翻译

本项目所有涉及英文到中文转换的部分均称为**翻译**，在流程里，包含翻译、校对和二次校对。

1. 请详细阅读并按照[本翻译内容要求](https://github.com/cfug/flutter.cn/wiki/Translation-Guide)、[本文档格式要求](https://github.com/cfug/flutter.cn/wiki/Translation-Spec)以及[本中文文案排版](https://github.com/cfug/flutter.cn/wiki/Chinese-Typography-Guide)作为参考，综合进行翻译；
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

## Pull Request

将相关 commit 提交至自己 Fork 的 Git 仓库后，发起 Pull Request。PR 过程中注意以下事项

1. 一次 PR 不要超过3个文件

2. PR Message 简要说明更新内容

## Review

发起 PR 后，将由除提交者以外的志愿者进行交叉 Review。每一个 PR 需要两位校对者 Review 才可进入 Merge 阶段。Review 期间注意一下事项

1. 翻译内容是否符合中文语境，是否存在机翻或疑似机翻的情况

2. 专业术语是否处理正确

3. 是否有错别字，是否排版不规范

4. Commit Message 是否提供有效信息

## Merge

在两位校对者确认 Review 完毕后，进入 Merge 程序。有仓库权限的志愿者将对 PR 进行 Merge 。期间注意以下事项

1. 最后确认 PR 涉及到的文件翻译是否正确

2. 确认无或者解决文件冲突后，Merge PR。

## Tag 说明

本次翻译计划，用 GitHub Tag 标明翻译所处的阶段

1. Waiting for review ： 当一位志愿者提交 PR 后，该 PR 进入 **Waiting for review** 阶段，其余志愿者可以认领并校对。该阶段的下一阶段为 **Reviewing** 

2. Reviewing : 表明该 PR 已经进入 Review 阶段，该 Tag 可以和 **Waiting for review** 共存，表示当前只有一位校对者在进行校对。当一个 PR 有两位校对者同时进行校对时。该 PR 将不再允许使用 **Waiting for review** 。该阶段的下一阶段为 **Reviewer 1 complete** && **Reviewer 2 complete**

3. Reviewer 1 complete : 当两位校对者其中一位校对完成后，该 PR 进入 **Reviewer 1 complete**

4. Reviewer 2 complete : 当两位校对者中的另外一位校对完成后，该 PR 进入 **Reviewer 2 complete**

5. Waiting for merging : 两位校对者完成校对后，该 PR 进入 **Waiting for merging** ，等待合并

5. Merged ： 完成合并
