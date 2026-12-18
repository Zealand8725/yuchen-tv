# 屿宸TV 频道数据

本仓库存放屿宸TV IPTV 播放器的在线频道数据，供 App 通过公网直链匿名拉取。

- `channels.txt`：在线频道表（App 点「重新加载频道」时拉取）
- `yuchen.m3u`：M3U 订阅文件

两个文件由每日自动化巡检任务更新，地址永久固定：

- 主直链（raw）：`https://raw.githubusercontent.com/Zealand8725/yuchen-tv/main/channels.txt`
- 备直链（jsDelivr CDN）：`https://cdn.jsdelivr.net/gh/Zealand8725/yuchen-tv@main/channels.txt`

> 本仓库为公开只读用途，请勿提交任何密钥、token 或个人敏感信息。
push test 2026-12-19 01:32:03
