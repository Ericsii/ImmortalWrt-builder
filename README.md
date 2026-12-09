# ImmortalWrt x86_64 Custom ImageBuilder

基于 ImmortalWrt 官方 ImageBuilder（默认 **25.12.2 / Linux 6.12 LTS**）的 GitHub Actions 自动打包仓库。

## 特性
- 保持与官方 100% 一致的内核哈希，刷机后可随时 `apk add` 安装官方源任意 `kmod-*` 模块
- 自动扩容 RootFS 分区（默认 `1024MB`）
- 首次启动自动设置 LAN IP (`192.168.40.1`) 并开启 **TCP BBR + fq**
- 内置 Intel I211 (`igb`)、AX210 (`iwlwifi`)、Intel 核显 (`i915`，Jellyfin 硬解)、NVMe、SMB/CIFS 驱动
- 集成 Docker / DockerMan、Tailscale、Samba4、NFS、vsftpd、Netdata、UPnP、TTYD、DiskMan 及常用网络工具
- 构建前自动校验 `packages.txt` 中每个包是否存在，源中缺失的第三方包会自动跳过并在 Actions Summary 中列出

## 使用方法
1. 按需编辑 [`packages.txt`](./packages.txt) 增删软件包。
2. 进入 GitHub 仓库的 **Actions** -> **Build ImmortalWrt x86_64 EFI Image** -> **Run workflow**。
3. 等待约 5~8 分钟，在构建详情页底部的 **Artifacts** 下载 `immortalwrt-*-generic-squashfs-combined-efi.img.gz`。
4. 刷盘前务必用 Rescuezilla / Live Linux 做好整盘备份。
