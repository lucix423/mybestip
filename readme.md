# mybestip

自用的 Cloudflare 优选 IP。

## 优选 IP 源

`random-region/mix.txt` 是本仓库发布的优选 IP 列表，每行格式为 `IP:端口#备注`。

启用 GitHub Pages 后，地址为：

https://lucix423.github.io/mybestip/random-region/mix.txt

在 edgetunnel 后台中使用：

1. 打开 `优选订阅生成`。
2. 选择 `自定义订阅（支持汇聚订阅）`。
3. 在 `自定义优选` 中填入上面的 TXT 地址并保存。
4. 客户端订阅链接仍在 edgetunnel 顶部的“获取节点链接”中复制。

> 该 TXT 只是优选 IP 源，不能直接导入代理客户端。

## 说明

- 本仓库仅用于个人使用，用于记录 / 存放自己测速筛选出的 Cloudflare 优选 IP（CDN 边缘节点）。
- 数据基于 CloudflareSpeedTest 测速结果，按延迟 / 速度自行筛选。
- 优选 IP 会随时间变化，结果仅供参考，不保证长期有效。
- 非商业用途，也不构成任何推荐；如需使用请自行测速验证。
