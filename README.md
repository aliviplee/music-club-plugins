# MusicClub Plugins Index

MusicClub 平台插件汇总索引仓库，聚合各平台已签名插件包的最新版本与校验信息。

## 在线导入

在 MusicClub 管理后台打开 **平台插件 → 导入插件 → 在线地址**，粘贴下方总源地址并点击 **解析地址**，即可勾选一键批量安装或更新：

```text
https://raw.githubusercontent.com/aliviplee/music-club-plugins/main/index.json
```

## 收录仓库

| 平台 | 发布仓库 | 单平台索引地址 |
| :--- | :--- | :--- |
| 网易云音乐 | [music-club-netease-music](https://github.com/aliviplee/music-club-netease-music) | `https://raw.githubusercontent.com/aliviplee/music-club-netease-music/main/index.json` |
| QQ音乐 | [music-club-qq-music](https://github.com/aliviplee/music-club-qq-music) | `https://raw.githubusercontent.com/aliviplee/music-club-qq-music/main/index.json` |
| 酷狗音乐 | [music-club-kugou-music](https://github.com/aliviplee/music-club-kugou-music) | `https://raw.githubusercontent.com/aliviplee/music-club-kugou-music/main/index.json` |
| 酷我音乐 | [music-club-kuwo-music](https://github.com/aliviplee/music-club-kuwo-music) | `https://raw.githubusercontent.com/aliviplee/music-club-kuwo-music/main/index.json` |
| 咪咕音乐 | [music-club-migu-music](https://github.com/aliviplee/music-club-migu-music) | `https://raw.githubusercontent.com/aliviplee/music-club-migu-music/main/index.json` |

## 安全说明

- 所有插件包均通过各自仓库的 GitHub Releases 分发，并内置 Ed25519 发布者签名。
- MusicClub 服务端在导入时会强制校验签名与清单 SHA-256，任何篡改或未签名包都会被自动拒绝。

## 免责声明

- 本仓库仅提供已签名插件包的索引与分发，不包含任何音频内容或用户数据。
- 仅供个人学习、研究与配合 MusicClub 客户端使用，禁止用于任何商业或违规用途。
- 本仓库内容按“原样（AS IS）”提供，不作任何明示或暗示的担保；与任何第三方音乐平台无任何隶属、合作或授权关系。
