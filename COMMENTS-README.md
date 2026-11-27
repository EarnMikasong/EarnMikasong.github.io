# 给博客加上评论（giscus）

本站是纯静态站，没有后端。评论用 **giscus**：它把评论存在你 GitHub 仓库的
Discussions 里，访客用 GitHub 账号登录即可评论，你不需要服务器、不用数据库、免费。

代码里已经在每篇文章底部放好了 giscus 的 `<script>`，只有两个值要替换：
`data-repo-id` 和 `data-category-id`（现在是 REPLACE_REPO_ID / REPLACE_CATEGORY_ID）。

## 启用步骤（约 5 分钟）

1. **仓库必须是 public**，并在仓库 Settings → General → Features 里勾选 **Discussions**。
2. 打开 https://giscus.app ，在 "Configuration" 里：
   - Repository 填 `EarnMikasong/EarnMikasong.github.io`
   - Discussion category 选 `Announcements`（或你新建一个 "Comments" 分类）
   - Mapping 选 `pathname`
3. 页面下方 "Enable giscus" 会生成一段带 **data-repo-id** 和 **data-category-id** 的代码，
   把这两个值复制出来。
4. 到 `posts/` 下每个 html 里，替换：
   - `data-repo-id="REPLACE_REPO_ID"` → 你的真实 repo id
   - `data-category-id="REPLACE_CATEGORY_ID"` → 你的真实 category id
5. 部署后再刷新文章页，评论区就出现了。

## 表情

- giscus 的评论框原生支持 emoji（和 GitHub 一样，输入 `:smile:` 或点表情按钮）。
- 如果只是想在自己写的文章正文里放表情，直接把 emoji 粘贴进去即可（本站已是 UTF-8）。

## 说明

- 评论数据在 GitHub Discussions 里，你可以在仓库的 Discussions 页直接管理/删除。
- 目前四篇文章共用同一份 giscus 配置（按 pathname 区分不同文章的讨论串）。
- 首页/列表页不显示评论，只有文章详情页有。
