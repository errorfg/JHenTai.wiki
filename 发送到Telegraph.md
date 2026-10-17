[English](Send-to-Telegraph) | 中文

# 发送到 Telegraph

详情页的 `Telegraph` 按钮把当前画廊的链接发给你自行部署的 [eh2telegraph](https://github.com/qini7-sese/eh2telegraph) 服务，由它转换为 Telegraph 页面，结果通过 Telegram 通知你。

E-Hentai、ExHentai、nhentai、wnacg、JM 的详情页都有这个按钮。wnacg 发送的是当前域名上的 `photos-index-aid` 链接，JM 发送的是章节链接，这两个来源需要 eh2telegraph 支持归档模式。

## 服务端需要提供的接口

应用通过 HTTP 接口与服务通信。上游 eh2telegraph 只有 Telegram 机器人，没有这个接口，需要自行实现或使用提供该接口的版本：

- `GET /health`：服务可用时返回 HTTP 200，不需要令牌。
- `POST /sync`：请求头 `Authorization: Bearer <令牌>`，请求体 `{"url": "<画廊链接>"}`；接受时返回 HTTP 202 与 `{"accepted": true, "url": "<规范化后的链接>"}`，拒绝时返回错误状态码，可附 `{"error": "<原因>"}`。

## 设置

`设置` → `高级` → `Telegraph 机器人（eh2telegraph）`：

| 设置 | 填写什么 |
| --- | --- |
| 服务地址 | 例如 `https://eh2telegraph.example.com`。没有写协议时补上 `http://`，末尾的 `/` 会被去掉。 |
| 访问令牌 | 服务要求的令牌，输入时隐藏。 |

两项都填好后，`测试连接` 请求 `/health`，提示"服务可达"或"服务不可达"。`/health` 不检查令牌，令牌错误要到实际发送时才会发现。

服务地址与令牌参与云同步（同步类型"Telegraph 机器人"）。

## 使用

- 未配置时按钮显示为灰色；长按按钮直接打开上面的设置页。
- 发送成功提示"已发送给 Telegraph 机器人，结果将通过 Telegram 通知"，并显示服务接受的链接。
- 发送失败提示"发送给 Telegraph 机器人失败"，后面是服务返回的原因、HTTP 状态码或网络错误。
