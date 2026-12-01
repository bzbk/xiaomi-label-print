# 米家标签打印机 · PC 直连

不经过米家 App、不需要小米账号，**电脑通过蓝牙直接打印**小米米家标签打印机
（`xiaomi.printer.label` / MJBQDYJ1-WC）。

![icon](app/assets/icon.png)

## 功能

- 字体：思源黑体 / 思源黑体 Heavy / 思源黑体 CN / 思源宋体 / 等线 / 黑体 / 得意黑 / 楷体 / 仿宋 / DejaVu Sans

- Electron 桌面客户端：文字 / 二维码 / 图片 → 实时黑白预览 → 一键打印
- 命令行：`text` / `qr` / `image` 三种模式，可多份
- 本地 HTTP 桥：供脚本或其它程序调用（`/api/status`、`/api/preview`、`/api/print`）
- 打印状态：电量、开盖、缺纸、过热、正在打印

## 下载

- GitHub Release: https://github.com/bzbk/xiaomi-label-print/releases
- Gitea Release: http://gitea.gofor.ltd/bzbk007/xiaomi-label-print/releases

产物：`MijiaLabel-x.y.z.AppImage`（Linux x86_64，含 Electron 运行时）、`xiaomi-label-printer-x.y.z-src.zip`（源码）。
AppImage 直接运行：`chmod +x MijiaLabel-*.AppImage && ./MijiaLabel-*.AppImage`

## 安装

依赖：
- Linux + BlueZ（蓝牙）
- Python 3（`bleak`、`Pillow`、`cryptography`）
- `zint`（生成二维码，仅 `qr` 模式需要）
- Node.js（仅开发/打包时需要）

```bash
pip install --user bleak pillow cryptography
sudo pacman -S zint           # Arch
npm install                   # 仅开发
```

## 使用

### 桌面客户端

```bash
npm start
```

主进程会自动拉起 Python 后端（`py/mijia_server.py`，127.0.0.1:17800），
然后打开编辑窗口：选「文字 / 二维码 / 图片」→ 输入内容 → 预览 → 打印。

### 命令行

```bash
cd py
python3 mijia_cli.py text "测试标签" --width-mm 40
python3 mijia_cli.py qr "https://part.gofor.ltd/part/3" --title "SS8050" --width-mm 40
python3 mijia_cli.py image logo.png --width-mm 40
python3 mijia_cli.py text "库存" --copies 3
```

### HTTP 桥

```bash
python3 py/mijia_server.py          # 127.0.0.1:17800
curl http://127.0.0.1:17800/api/status
curl -X POST http://127.0.0.1:17800/api/print -H 'Content-Type: application/json' \
  -d '{"type":"text","text":"hello","width_mm":40,"copies":1}'
```

## 协议（逆向结果）

| 项 | 说明 |
|---|---|
| BLE 服务 | `0000fe95-...`（小米 MIoT），写 `0x001F`，状态 `0x0020` |
| 帧 | `A3 20` + u16le(密文长) + AES-128-CBC 密文 + 自定义 CRC32(小端) |
| 密钥 | key `99B829436CDD5647AADB8816F73E8644`，IV `0001020F3CF899ABABCD25318DF446B1` |
| CRC | `zlib.crc32(data, 0x76953521)` |
| 打印 | 初始化 → `11 05 0B`(高96/宽) → `11 05 0D` 位图分包(1800B) → `11 05 0C` |
| 位图 | 1bpp，**列优先、列内自下而上**，MSB 优先 |
| 分包 | BLE 写 **204B/包 + 30ms 间隔**（小包会被设备忽略） |

详见 `docs/PROGRESS.md`、`docs/mijia-ble-channel.md`（MiBle 通用通道规格）。

## 坑

1. 打印机电池供电，空闲自动关机；连接前先扫描确认在广播
2. 手机米家连着会占用连接：关手机蓝牙或用 ADB 关
3. 发完结束命令要等打印完成再断开
4. 位图高度固定 96 点（≈12mm），宽度 = mm × 8 点

## 发布

`tools/release.sh` 会打包 AppImage/zip 并发布到 GitHub 与 Gitea Releases。

## License

MIT © GoFor (bzbk)
