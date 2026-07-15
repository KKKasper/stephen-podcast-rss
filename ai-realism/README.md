# RSS 发布包：AI 现实主义

这个文件夹是公开托管用的最小包。

## 文件说明

- `feed.xml`：播客 RSS 主文件。
- `cover.jpg`：节目封面。
- `episodes/*.mp3`：4 条音频文件。

## 使用方法

1. 把 `rss_public` 文件夹内容上传到公网 HTTPS 托管位置。
2. 假设公网目录为 `https://example.com/podcast/ai-realism/`，RSS 地址就是 `https://example.com/podcast/ai-realism/feed.xml`。
3. 上传后，把 `feed.xml` 里的 `https://example.com/podcast/ai-realism` 替换为真实公网地址。
4. 把 `CHANGE_ME_OWNER_EMAIL@example.com` 替换为节目 owner 邮箱。
5. 用 RSS 验证器检查。
6. 再提交给 Apple Podcasts、Spotify、小宇宙等平台。

## 当前状态

- 本地草稿已生成。
- 真实公网地址待定。
- owner email 待替换。
- 封面为已有 AI 类封面占位；如需和小宇宙/喜马拉雅完全一致，需要替换 `cover.jpg`。
