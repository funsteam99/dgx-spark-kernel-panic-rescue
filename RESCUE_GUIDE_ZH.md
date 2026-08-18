# NVIDIA DGX Spark (GB10, ARM64) Kernel Panic 救援與故障排查完整筆記

## 📌 一、 問題現象與背景

* **設備型號**：NVIDIA DGX Spark（GB10 / Grace Blackwell 架構，ARM64 / AArch64）
* **觸發情境**：透過 DGX Dashboard Web 介面或 `apt upgrade` 執行系統核心更新後重開機。
* **錯誤畫面**：
  ```text
  KERNEL PANIC!
  Please reboot your computer.
  Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
  ```
* **外在症狀**：
  - 開機進入 Kernel Panic 後停滯數十秒，隨後自動觸發 Watchdog / Panic 重啟，陷入開機死循環。
  - 按 `Shift` / `Esc` 均無法叫出 GRUB 選單（直接被 UEFI 攔截進 BIOS 或直接載入預設項）。

---

## 🔍 二、 根本原因深度剖析（社群已知災情）

在 NVIDIA 開發者論壇與社群中，這是一個**高度已知的更新中斷災情**。

### 1. 套件安裝觸發機制（Post-installation Triggers）
Linux（Ubuntu/Debian）在安裝新核心（如 `linux-image-6.17.0-1029-nvidia`）時，標準流程依序為：
1. **DKMS 模組編譯與部署**（如 NVIDIA 595.84 顯卡與 UVM 驅動）。
2. **生成開機暫存映像檔（`update-initramfs`）** ⬅️ **災情發生點**
3. **更新開機引導設定（`update-grub`）**。

### 2. 故障鏈條（Failure Chain）
```mermaid
flowchart TD
    A[DGX Dashboard / apt 觸發 6.17 核心更新] --> B[DKMS 檢查 595.84 驅動模組]
    B -->|報錯: Module already installed at version 595.84, override by specifying --force| C[dpkg postinst 腳本異常中斷 Exit Code 1]
    C --> D[核心封裝流程卡死 / 未執行 update-initramfs]
    D --> E[系統被自動重啟 / Dashboard 觸發重開機]
    E --> F[GRUB 載入 vmlinuz-6.17，但找不到對應的 initrd.img]
    F --> G[Kernel Panic: VFS Unable to mount root fs on unknown-block 0,0]
```

* **現場鐵證**：
  透過 SSH 檢視 `/boot` 目錄時發現：
  - `vmlinuz-6.17.0-1029-nvidia` 存在（已設為預設核心）。
  - 軟連結 `initrd.img -> initrd.img-6.17.0-1029-nvidia` 存在。
  - **但實際上磁區內根本不存在 `initrd.img-6.17.0-1029-nvidia` 實體檔案**（只有舊版的 1026、1021、1015、1014）！

---

## ⚠️ 三、 救援過程中的關鍵「踩坑點」與硬體特性

在嘗試透過 Live USB 救援時，遇到了 ARM64 / 專用伺服器硬體的特殊相容性問題：

### 踩坑 1：Generic Ubuntu Server Live USB 鍵盤失效與 Casper 丟失
* **現象**：使用公版 `Ubuntu 24.04 Server ARM64` ISO 製作隨身碟開機時，進入系統後 USB 鍵盤燈熄滅且凍結，並報錯 `stdin: Invalid argument` 與 `Unable to find a medium containing a live file system`。
* **原因**：
  - 公版 Ubuntu Server 核心缺少 DGX Spark 專屬主機板的 USB XHCI PHY 電源管理交接驅動，當 Linux 核心接管控制權時，USB 匯流排被重置並斷電。
  - Server 版 Live 映像檔預設導向 Serial Console（序列埠 / BMC），導致標準輸入通道（stdin）中斷。

### 踩坑 2：GRUB 選單被隱藏且 Timeout 被歸零
* **現象**：開機狂按 Shift 或 Esc 始終無法叫出 GRUB 開機選單。
* **原因**：
  系統內存在 `/etc/default/grub.d/no-grubmenu.cfg` 設定檔，將以下參數強制寫死：
  ```text
  GRUB_TIMEOUT=0
  GRUB_TIMEOUT_STYLE=hidden
  GRUB_RECORDFAIL_TIMEOUT=0
  ```
  這使得開機選單以 0 秒跳過，完全不給使用者按鍵切換核心的機會。

---

## 🚀 四、 最佳且正確的「黃金修復路徑」（SOP）

整個救援過程中最精準、免重灌且資料 100% 完好的標準流程如下：

### 階段 1：利用任意 USB GRUB 或原生 GRUB 進入舊核心

由於硬碟內原本就保留著上一版**完好無損且帶有原廠專屬驅動的舊核心（如 6.14 或 6.11）**：

1. **進入 GRUB 命令列**：
   * 插上任意可開機的隨身碟，在 GRUB 選單出現時按下 **`c`** 鍵進入 `grub>` 命令列（此時為 UEFI 韌體控制階段，鍵盤 100% 正常）。
2. **定位並啟動舊版原廠核心**：
   ```text
   grub> ls (hd0,gpt2)/boot/
   # 尋找同時具有 vmlinuz 與 initrd.img 的舊版本（例如 6.14.0-1015-nvidia）

   grub> set root=(hd0,gpt2)
   grub> linux /boot/vmlinuz-6.14.0-1015-nvidia root=/dev/nvme0n1p2 rw
   grub> initrd /boot/initrd.img-6.14.0-1015-nvidia
   grub> boot
   ```
3. 系統即會利用原廠 6.14 核心正常開機，鍵盤、螢幕、網路（Tailscale/SSH）全面復活！

---

### 階段 2：系統內永久修復（本機或 SSH 遠端）

進入系統後，執行以下一鍵修復腳本：

```bash
# 1. 修復中斷的套件狀態
sudo dpkg --configure -a

# 2. 為所有核心（特別是 6.17-1029）完整生成 initramfs
sudo update-initramfs -c -k 6.17.0-1029-nvidia
sudo update-initramfs -u -k all

# 3. 破除 GRUB 隱藏選單（覆寫 no-grubmenu.cfg 並修改 default/grub）
printf "GRUB_TIMEOUT=5\nGRUB_TIMEOUT_STYLE=menu\nGRUB_RECORDFAIL_TIMEOUT=5\n" | sudo tee /etc/default/grub.d/no-grubmenu.cfg
sudo sed -i 's/^GRUB_TIMEOUT_STYLE=.*/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=5/' /etc/default/grub

# 4. 更新 GRUB 開機設定
sudo update-grub
```

---

## 🛡️ 五、 未來預防與日常維護建議

1. **避免透過 Dashboard「一鍵重啟」更新**：
   - 建議在終端機手動執行 `sudo apt update && sudo apt dist-upgrade`。
   - 更新完畢後，在重開機前務必手動檢查 `/boot`：
     ```bash
     ls -la /boot/initrd.img-$(uname -r | cut -d'-' -f1)*
     ```
     確認最新安裝的核心都有對應且體積正常（約 70~85MB）的 `initrd.img` 存在，再執行 `sudo reboot`。

2. **保留 5 秒 GRUB 開機選單**：
   - 本次已將 `GRUB_TIMEOUT=5` 寫入設定，未來若不幸再遇到新核心異常，開機時畫面上會直接停留 5 秒選單，只需選擇 `Advanced options for Ubuntu` 即可直接選用舊核心進入，徹底告別 Panic 死循環！
