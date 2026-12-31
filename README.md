# SubLive AI / 随译 AI 内容站

独立站（与离线版 sublive.ldtiger.com 分开、互链分流），目标域名
`subliveai.ldtiger.com`。Astro 静态站，`npm run build` 输出 `dist/`。

## 上线前待补（真值，不许编）
- [x] App Store 链接已填（中国区 id6847000514，2026-12-31 商店页核对）
- [x] 商店名「随译 AI」/ 副标题「实时视频字幕翻译 · 画中画同传导出」/ iOS 18.0+ / 60+ 语种自动识别 / SRT·TXT 导出，已补进首页
- [ ] 美区等其他区商店名与链接（公开搜索未索引，确认上架范围后补）
- [ ] 试用时长真值（商店页未写）
- [ ] App 图标与真机截图（替换首页示意字幕卡）
- [ ] 扩到 9 语言（en/ja/ko/es/de/fr/pt-BR/zh-TW/zh-CN，与其他站一致）

## 部署（2026-12-31 已完成）
- GitHub 仓 ldtech007/subliveai（推 main 自动部署，推送脚本 scripts/push-to-main.py）
- Cloudflare Pages 项目 subliveai（npm run build / dist），subliveai.pages.dev
- DNSPod CNAME subliveai → subliveai.pages.dev（TTL 600），自定义域名 Active + SSL
- 线上已验 https://subliveai.ldtiger.com 与 /zh-cn/
- 待办：离线版站与主站各加一条互链到本站；扩 9 语言；补图标/截图/og 图

## 口径红线
- 云端版音频上传给 Soniox，绝不借离线版「不上传」卖点；对比表已写明。
- 不写价格数字、不写评分（0 评分不造假）、不写未确认的语言数/延迟。
