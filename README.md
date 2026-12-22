# X-T4 SD 卡启动改版固件（v2.12）

FUJIFILM X-T4（固件 2.12）的 **SD 卡冷启动** 改版固件：不刷机内闪存，插卡冷启即在内存里运行改版固件；拔卡 / 拔电池立刻恢复原厂。

底子是 [XT4-research/xt4-212-patcher](https://github.com/XT4-research/xt4-212-patcher) 的改版固件，套用 FujiMod full-image cold 布局（`ffinit.bin` + `ffboot.bin`）。

## 功能

- **胶片模拟**：黑白 / SEPIA 两个槽位替换为 NOSTALGIC Neg. / REALA ACE，取景、拍照、录像都变彩
- **画幅**：4:3 / 5:4 / 65:24 / 1:1
- **录像时长**：20 / 30 分钟 → 2 小时
- **菜单**：新胶片模拟名字 + 图标（35 国语言）
- F-Log2 等其余改动见 xt4-212-patcher

## 文件（卡根目录恰好 2 个）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `ffinit.bin` | 43,112 B | `437e7555362a4493adbad21f1d87ecbe6a0cdb11b556f755d0c0392f6a08989b` |
| `ffboot.bin` | 70,504,448 B | `9d1ef1e85e0f48a8e3dbf05e85a906ea81816462f7c6bb23a199419d85203163` |

下载：[Releases](../../releases) 里的 `X-T4-2.12-SDboot.zip`。

## 用法

1. SD 卡格式化（exFAT 或 FAT32），根目录只放 `ffinit.bin` + `ffboot.bin`（先拷 `ffboot.bin` 再拷 `ffinit.bin`），插 **1 号槽**。
2. 相机先切到 **PROVIA**，自动关机设为 **关**。
3. 按住 **Fn1 + 后拨轮** 同时开机（冷启动）。
4. 绿灯亮 + 黑屏约 **65 秒** 后进入系统 = 成功。
5. 失败（绿灯不亮 / 黑屏超过 3 分钟）：拔电池、拔卡，即回原厂。

## 注意

- 关机、休眠、拔卡后都会回到原厂固件；改版只存在于内存，机内固件一个字节都没动。
- RAW 在 Capture One / Lightroom 里可能仍按 Monochrome / Sepia 渲染，手动选 Camera Profile 即可。
- 冷启动固定约 65 秒（把 70.5 MB 的 `ffboot.bin` 读进 RAM 的时间）。
- 可选「快启版」：`ffinit.bin` 跳过 70.5 MB 的 CRC32 校验，约省 1–3 秒（见 Releases 的 `X-T4-2.12-SDboot-fastboot.zip`）。
- 仅适用于 X-T4 固件 2.12，其他机型 / 版本不要用；仅供研究，使用后果自负，与 FUJIFILM 无关联。

## 版本

- **v1.0**（2026-12-21）：真机验证通过 —— 滤镜与菜单名字 / 图标同时生效

## 致谢

- [XT4-research/xt4-212-patcher](https://github.com/XT4-research/xt4-212-patcher) — 固件补丁
- FujiMod — SD 卡启动布局
