# 🚀 VPS 综合性能测试脚本（weiruan-vps）

[![Stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-vps)](https://github.com/weiruankeji2025/weiruan-vps)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue.svg)](https://weiruan.org)

威软科技出品的 VPS 综合性能测试工具：一条命令测完系统、CPU、内存、磁盘与网络，并自动生成 Markdown 测试报告。

## 功能亮点

- 📊 **全面测试**：系统信息（系统/内核/架构/CPU/内存/磁盘/虚拟化/运行时间）、CPU 单核与多核、内存读写、磁盘 I/O 读写、网络（公网 IP、地理位置、运营商、到百度/腾讯云/阿里云/Google 的延迟、国际节点下载速度）
- 🎯 **智能评分**：各项目自动评级（优秀/良好/一般），如 CPU 单核 <10s、磁盘 >500 MB/s（SSD）、延迟 <50ms 为优秀
- 📝 **Markdown 报告**：测试后在当前目录生成 `vps_test_report_YYYYMMDD_HHMMSS.md`，终端同步显示完整报告
- 🛠️ **自动依赖**：自动检测并安装 `curl`、`wget`、`bc`、`sysstat`，开箱即用
- 🎨 **精美界面**：色彩分明的终端输出，测试过程一目了然

## 安装 / 使用

系统要求：Linux（Ubuntu / Debian / CentOS / RHEL 等），需要 root 权限与网络连接。

一键测试：

```bash
curl -fsSL https://raw.githubusercontent.com/weiruankeji2025/weiruan-vps/main/vps_test.sh | sudo bash
```

或者使用 wget：

```bash
wget -qO- https://raw.githubusercontent.com/weiruankeji2025/weiruan-vps/main/vps_test.sh | sudo bash
```

手动安装：

```bash
git clone https://github.com/weiruankeji2025/weiruan-vps.git
cd weiruan-vps
chmod +x vps_test.sh
sudo ./vps_test.sh
```

常见问题：提示需要 root 权限时用 `sudo` 运行；网络测试失败先检查服务器外网与 ICMP 是否被限制；依赖安装失败可手动 `apt-get install -y curl wget bc sysstat`（CentOS/RHEL 用 `yum`）；磁盘测试异常请确保 `/tmp` 至少有 2GB 空间。

> 与同类脚本的区别：本仓库是**综合性能测试**（硬件与网络跑分）；只想测流媒体解锁请用 [weiruan-vps-test](https://github.com/weiruankeji2025/weiruan-vps-test)；更多运维脚本合集见 [weiruan-scripts](https://github.com/weiruankeji2025/weiruan-scripts)。

## 相关项目

- 🧰 [威软工具箱](https://weiruan.org/index.php/tools/) — 威软科技全部在线工具入口
- 📺 [weiruan-vps-test](https://github.com/weiruankeji2025/weiruan-vps-test) — 流媒体解锁检测专用脚本（120+ 平台）
- 🛠️ [weiruan-scripts](https://github.com/weiruankeji2025/weiruan-scripts) — 威软运维脚本合集

## License

[MIT](LICENSE) © weiruankeji2025
