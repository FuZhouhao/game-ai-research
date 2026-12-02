# 源文归档｜Version control is not the same as version numbers（Raymond Chen）

## 一、元信息

- **原始 URL**：https://devblogs.microsoft.com/oldnewthing/20261130-05/?p=112904/
- **抓取日期**：2026-12-02
- **类型**：博客文章（Microsoft DevBlogs · The Old New Thing，作者 Raymond Chen，发布于 2026-11-30）
- **关联条目**：2026-12-02 详尽情报条目 32（daily/details/2026-12-02-game-practices.md）
- **存档目的**：原文全文存档防 link rot；文中「版本控制 ≠ 版本号」论断及评论区工程实践（三连编译可复现校验、`git rev-list --all --count` 不可线性化等）对团队发布流程有直接参考价值

## 二、借鉴要点

1. **版本控制与版本号是两个问题**：前者记录源码历史、协调多人改动；后者是「把一个数字写进构建产物可访问的位置」（版本资源/manifest），归属发布管理而非源码管理。
2. **Comic Chat 开源事故的根因**：README 注明 v1.0-pre 与 v1.0 共享同一内部版本号（rup 206, "Beta 2"），根因是发布清单漏掉「更新内部版本号」一步，不是版本控制系统失职；研究部门项目以「最近一次发你的代码」当版本号，缺乏面向大众市场的发布纪律。
3. **自动推导版本号的坑**（脚注）：不能只用分支名（同分支所有提交同号）；用 `git describe` 需处理未提交本地改动不出现在输出的问题；且 `v1.2-15-g314159` 与 `v1.2-15.g271828` 无法比较新旧。
4. **评论区·三连编译可复现校验**（GL）：发布前 `git clean -dxf` 后编译一次、在其上再编译一次、clean 后再编译一次，三次产物必须一致。
5. **评论区·`git rev-list --all --count` 做构建号被放弃**（GL）：并非所有 DAG 都能扩展成线性序；另有滚动 CRC 管理二进制版本（类 EA "LORE VCS"）、解析接口定义自动计算 semver 升级位（Frédéric B.）等补充方案。

## 三、原文全文存档

> 口径说明：**非逐字全文**。来源为 curl 抓取 HTML 后经脚本（html.parser）转纯文本，仅保留文章正文、作者信息与评论区文字，页面导航/页脚/分享按钮等残留省略；正文与评论文字逐句保留、未做改写。

---

**【原文开始】**

 November 30th, 2026

 2 reactions 

Version control is not the same as version numbers

 Raymond Chen

A few months ago, Microsoft Comic Chat was released as open source. Comic Chat was an IRC client that rendered the conversation in the style of a comic book, with automatic placement of characters, speech balloons, and character expressions. Perhaps its most notable (though perhaps not necessarily greatest) contribution to the world is that it introduced the widely-derided font Comic Sans. (Though to be honest, the derision is not directed at the font itself, which is a perfectly fine font, but rather to its misuse and overuse.)

In the README for the Comic Chat repo, it notes,

v1.0-pre and v1.0 share the same internal version number (rup 206, “Beta 2”)…

In response to this, someone asked with disbelief, “How can Microsoft have messed up the version numbering? Don’t they use version control?”

Version control is not the same as version numbering.

Version control is for recording an accurate history of the source code, and allowing developers to make changes to that source code in a coordinated manner.

Version numbering is where you stamp a number into a file to declare “This is version 1.0.” You have to put it in a place that the build process itself can access, such as a version resource or a manifest.¹ And it is typically updated by editing a value in a file that is part of the source code, like a resource script or a manifest file. (Or a data file that is in turn used to generate the version resource or manifest or whatever.)

In other words, version numbering is a release management problem, not a source control problem.

Somebody decided to publish a new version of Comic Chat but didn’t go through the full release management checklist, so they missed the step that says “Update the internal version number.”

Comic Chat was a product of the Research division, and my understanding is that projects over in Research are not often put in a situation where they require release management diligence at a level suitable for mass-market software. Their primary audience is other researchers, and it’s usually sufficient to say that the “version number” is just “whatever code drop I sent to you most recently.”

So yeah, the internal version number didn’t get incremented before a public release. Don’t blame the version control system. Blame the release management team. (Which for a project in the Research division is probably the same people who did the coding.)

¹ Alternatively, you could have the build process attempt to infer the version number from some other source. You can’t use just the branch name because that would cause all commits from that branch to have the same version number. You could try to build a version number from git describe, though you will have to remember to handle the case where there are uncommitted local changes, since they don’t show up in git describe. And even git describe won’t help you figure out whether v1.2-15-g314159 is older or newer than v1.2-15.g271828

.

- 

- 

- 

- 

- 

- 

- 

- 

- 

Category

- Old New Thing

Topics

- Other

Share

- 

- 

- 

Author

Raymond Chen

Raymond has been involved in the evolution of Windows for more than 30 years. In 2003, he began a Web site known as The Old New Thing which has grown in popularity far beyond his wildest imagination, a development which still gives him the heebie-jeebies. The Web site spawned a book, coincidentally also titled The Old New Thing (Addison Wesley 2007). He occasionally appears on the Windows Dev Docs Twitter account to tell stories which convey no useful information.

 9 comments 

 Join the discussion.

Leave a commentCancel reply

Sign in

 Sort by :

Newest

 Newest
 Popular
 Oldest

- 

 Bill Raiford 

 5 hours ago 

 0 

 Copy link to comment by Bill Raiford

 Collapse comment by Bill Raiford 

My ibgib.space prototype unifies version control with package management, with the latter preventing you from footgunning yourself. If you attempt to commit a package with an existing version number, it’s either a no-op if byte equivalent, or it’s an error. It also unifies meta-text like commit messages, issue tracking, etc., as well as assets in the near future. It can do this because the underlying graph storage substrates can differ per use case, and we’ve implemented a rolling CRC mechanism similar to the recent LORE VCS from EA so version binaries doesn’t blow up storage size.

- 

 Frédéric B. 

 December 1, 2026 
 · Edited 

 0 

 Copy link to comment by Frédéric B.

 Collapse comment by Frédéric B. 

For libraries, I would love something that could parse the generated interface definitions for the new build and the latest previous one, and compute a version increase based on whether any breaking changes were detected.

- 

 GL 

 1 day ago 

 0 

 Copy link to comment by GL

 Collapse comment by GL 

I once thought about using `git rev-list –all –count` as the build number, but abandoned this idea because not all DAGs can be extended to a linear order.

> where there are uncommitted local changes

When I release a version, I always compile 3 times (1. after git clean -dxf; 2. again on top of the first compilation; 3. again after git clean -dxf) and make sure they all match, for reproducibility.

- 

 Evelyn Wersmann 

 4 hours ago 

 0 

 Copy link to comment by Evelyn Wersmann

 Collapse comment by Evelyn Wersmann 

I use the count of ancestors returned from 

hg log -r 'ancestors(.)'

. Not sure how similar that is to your git suggestion. Absent history modification, this number is unique to a given changeset. But you can only compare two ancestor-count revisions easily if both are from the same branch/head.

- 

 pete.d 

 1 day ago 

 0 

 Copy link to comment by pete.d

 Collapse comment by pete.d 

“it introduced the widely-derided font Comic Sans”

I beg to differ. Comic Chat came out in 1996. The Comic Sans font was the primary font in Microsoft’s 3D Movie Maker, which came out in 1995.

I would argue that it was 3DMM that introduced the font, not an app release later.

- 

 Ian Yates 

 10 hours ago 

 0 

 Copy link to comment by Ian Yates

 Collapse comment by Ian Yates 

3DMM, and its Nickelodeon variant, were released at just the right time for me age-wise. I was a teenager with a bit of spare time and found it easy to use. Good times!

I just looked it up and see they’ve released the source code.

Load more comments

**【原文结束】**

---

本文档为研究用途的原文存档，版权归原方（© Microsoft / Raymond Chen）。
