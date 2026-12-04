# 鲸鲸小镇公开内容

由游戏制作 DSH 发布。客户端先读取 `latest.json`，校验指向的 `today.json` 的原始 UTF-8 SHA-256 和北京时间有效期。保留最近一次校验通过的包，供跨提交缓存短暂不一致时回退。

`diary.json` 保存最新已公开日记，可能属于过去日期。`cg-manifest.json` 保存审核通过的场景。PNG 哈希在 `sha256`，WebP 哈希取自 `previewUrl` 的完整哈希文件名。CG 以作品来源与 L1 授权登记为准。

日记的独立来源、CG 审核记录与完整哈希见 [PROVENANCE.md](PROVENANCE.md)。