# [Povgame Wx](https://github.com/povgame/povgame-wx)
基于微信原生 WXML / WXSS / JS 开发的 povgame 小程序微信端，只上游戏与工具。

## 启动 / 校验

- 图形界面：微信开发者工具打开本目录（AppID 填到 `project.config.json`）
- 命令行（需先在工具「设置 → 安全设置」开启服务端口，或首次执行时输入 `y`）：
  ```bash
  # 打开项目（会启动 IDE 并编译）
  "/Applications/wechatwebdevtools.app/Contents/MacOS/cli" open --port 9420 --project .
  # 真机预览（要真实 AppID，游客模式会被服务端拒）
  "/Applications/wechatwebdevtools.app/Contents/MacOS/cli" preview --project . --qr-format image --qr-output ./qr.png
  ```
- 当前 `appid` 是 `touristappid`（游客模式）：能打开、能编译、模拟器能跑，但**预览 / 上传会报 `invalid appid`**，等申请到正式 AppID 再替换
- 只有一页 `pages/index`（内容就三个字"空页面"），`components/` `utils/` 是空目录
- 接口走 `wx.request` / `wx.connectSocket`，契约见 `povgame-docs` 的「接口契约」

## 许可证

本项目采用 [Business Source License 1.1（BSL 1.1）](LICENSE)，具体条款请参阅 [LICENSE 文件](LICENSE)。
