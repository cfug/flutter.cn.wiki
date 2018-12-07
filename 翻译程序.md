# Flutter 中文文档翻译程序

目前参与项目翻译的志愿者都是技术人员，翻译程序基于 Git-Flow 进行执行

目前翻译过程确认为

1. 翻译

2. 提交

3. Pull Request

4. Review

5. Merge

以下将分别做出说明

## 翻译

翻译指将英语原文翻译至中文的行为，目前需要注意以下原则

1. 尽可能精准的进行翻译

2. 禁止机翻

3. 确保翻译结果贴近中文表述

4. 确保无错字，且排版正确

5. 维护术语表

## 提交

在确认自己翻译的内容正确并自查完成后，按照 git commit 规范进行提交，提交需要注意以下事项

1. 请确保细粒度的提交，尽可能做到一个 commit 只作用于一个文档

2. 确保 commit message 清晰明了，推荐使用如下模板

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
