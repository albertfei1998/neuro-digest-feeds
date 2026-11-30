# 神经介入日报与每周 SCI 文献速览（RSS）

这两个公开的 RSS 2.0 源提供**全文**，适合在 [Reeder](https://reederapp.com/) 中订阅：打开一篇就能读完整期内容，而不是只有一行摘要。

本仓库是公开的。知道下面链接的人都可以读到这些日报和周刊。内容为个人整理的公开信息摘要，不是官方期刊，也不代表 FDA 或其他监管机构。

## 在 Reeder 中添加

在 Reeder 中选择添加订阅，把下面两个地址分别粘贴进去。

**神经介入AI与MedTech产业日报**

https://cdn.jsdelivr.net/gh/albertfei1998/neuro-digest-feeds@main/feeds/daily.xml

**每周SCI文献速览**

https://cdn.jsdelivr.net/gh/albertfei1998/neuro-digest-feeds@main/feeds/weekly.xml

如果上述地址暂时无法抓取，可以使用 GitHub 原始文件地址（有些阅读器会把它当作纯文本，但通常仍能解析为 RSS）：

- https://raw.githubusercontent.com/albertfei1998/neuro-digest-feeds/main/feeds/daily.xml
- https://raw.githubusercontent.com/albertfei1998/neuro-digest-feeds/main/feeds/weekly.xml

## 阅读说明

- 每一期对应一条 RSS 条目；列表按时间从新到旧排列。
- 条目摘要只放「一分钟概览」或导语；完整正文在全文栏。
- 周刊原文如未写具体钟点，条目发布时间统一记为该期日期的 00:00（Asia/Shanghai，UTC+8），不是实测发布时间。
- jsDelivr 有缓存，新一期发布后，可能要过一段时间才会出现在该地址。若需要立刻看到最新一期，可先用上面的 GitHub 原始文件地址刷新，或在 jsDelivr 链接中暂时改用具体 commit。

如需启用 GitHub Pages（可由仓库 Settings → Pages → 从 `main` 分支的根目录发布），之后也可改用：

- https://albertfei1998.github.io/neuro-digest-feeds/feeds/daily.xml
- https://albertfei1998.github.io/neuro-digest-feeds/feeds/weekly.xml
