# 🧰 墨卡离线效率工坊 Moka Toolbox

> **4 款 100% 本地离线单文件 HTML 效率工具** — 零安装、零框架、零后端、零订阅、绝不上传任何隐私文件。拔掉网线双击浏览器照常秒开！

🌐 **在线免费体验（GitHub Pages）**：https://13681687142qw-spec.github.io/moka-toolbox/  
🛒 **Pro 完整离线单文件版（¥2.9 起 / 4合1全家桶 ¥9.9 永久买断）**：https://afdian.com/a/markcard  
🔑 **已购用户免网盘自助提货（AES-256 浏览器解密）**：https://13681687142qw-spec.github.io/moka-toolbox/download.html

---

## 🛠️ 工具矩阵一览

| 工具名称 | 核心痛点与场景 | 在线免费体验 (Lite) | Pro 离线完整版 |
| :--- | :--- | :---: | :---: |
| **🛡️ 印章水印卫士 WatermarkGuard** | 身份证/营业执照/合同防盗水印 + 自动抹除 EXIF/GPS + 抗 AI 双层纹 + 限 ≤500KB 压缩 + 批量 ZIP | [在线试用](https://13681687142qw-spec.github.io/moka-toolbox/watermark.html) | **¥3.9** 永久买断 |
| **📐 极速拼版工坊 PrintPack** | UV 水晶标 57×100cm 自动排满 + 真实 300DPI `pHYs` PNG + 精确毫米印刷 PDF + 证件照换底排版 + 九宫格 ZIP | [在线试用](https://13681687142qw-spec.github.io/moka-toolbox/printpack.html) | **¥4.9** 永久买断 |
| **🧹 数据洗剪吹 SheetClean** | CSV/Excel/JSON 自动修 GBK 中文乱码 + 多表合并去重 + 手机号/身份证一键脱敏 + 正则替换 + 转 SQL/Markdown | [在线试用](https://13681687142qw-spec.github.io/moka-toolbox/sheetclean.html) | **¥2.9** 永久买断 |
| **✨ 墨卡排版 MarkCard Studio** | 同一份 Markdown 一键微信公众号无损排版（外链自动转脚注）+ 小红书 3:4 知识卡片 2x 无水印批量 ZIP | [在线试用](https://13681687142qw-spec.github.io/markcard-studio/) | **¥4.9** 限时特惠 |
| **🎁 4 合 1 永久全家桶** | 一次打包带走上述全部 4 款 Pro 单文件离线工具 + 10 套 Markdown 模板 + 使用手册 | — | **¥9.9**（立省 ¥6.7） |

---

## 💡 为什么要做「纯离线单文件 HTML」？

1. **真隐私零上传**：身份证、营业执照、个人证件照、公司财务账单、客户手机号全部只在你自己的浏览器内存中计算，按 `F12` 看 Network 面板**零外部网络请求**。
2. **真零依赖高可靠**：
   - 纯原生 JS 实现标准 `Store/CRC32` ZIP 打包（设置 UTF-8 `0x0800` 标志位防 Windows 中文乱码）
   - 纯原生 JS 二进制注入 PNG `pHYs` 300DPI 物理分辨率块，PS / 印刷厂打开即精确厘米尺寸
   - 纯原生 60 行 PDF 1.4 生成器，写入精确毫米 `MediaBox`
   - 原生 `TextDecoder('gb18030')` 自动修复 Windows Excel / 支付宝 / 微信 CSV 中文乱码
   - 浏览器原生 WebCrypto `PBKDF2 + AES-256-GCM` 客户端解密提货，无需任何网盘限速下载
3. **一次保存，永不停服**：单个 HTML 文件仅 18~40KB，Windows / macOS / Linux 任意现代浏览器双击即跑。

---

## 📄 开源协议

本仓库中的在线 Lite 体验版及提货页面代码采用 MIT 协议开源；Pro 完整单文件版本支持通过 [爱发电主页](https://afdian.com/a/markcard) 一次买断支持独立开发。

---

## 📸 工具界面实拍

### 统一工具集首页
![Moka Toolbox](https://13681687142qw-spec.github.io/moka-toolbox/shot-hub-home.png)

### 1. 印章水印卫士 WatermarkGuard Pro（双层抗 AI 水印 + 自动抹除 EXIF）
![WatermarkGuard Pro](https://13681687142qw-spec.github.io/moka-toolbox/shot-watermark-pro.png)

### 2. 极速拼版工坊 PrintPack Pro（57×100cm 300DPI 水晶标拼版 & 证件照一键换底）
![PrintPack GangSheet](https://13681687142qw-spec.github.io/moka-toolbox/shot-printpack-gang.png)
![PrintPack ID Photo](https://13681687142qw-spec.github.io/moka-toolbox/shot-printpack-id.png)

### 3. 数据洗剪吹 SheetClean Pro（自动修 GBK 乱码 + 一键隐私脱敏 + SQL 生成）
![SheetClean Pro](https://13681687142qw-spec.github.io/moka-toolbox/shot-sheetclean-pro.png)
