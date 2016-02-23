# Lab2 Preview Report
### Topics
* Introduce kermit and U-boot
* Introduce root

### Introduce kermit and U-boot
* **Introduction**

  kermit代表一系列(或網絡)連結的通訊軟體，其能夠良好的適用在大多數的電腦或者是operating system上。它提供了一個一致的方法在許多不同的電腦和operating system上進行file transfer, terminal emulation, script programming,和character set conversion。
  kermit在其初始化文件(.kermrc)執行的命令，優先於它執行任何其他命令，所以我們可以很容易地利用適當的初始化命令來制定他的行為。
U-boot則是用於ARM版上的標準boot loader，boot loader指的是加載了一些operating system或是其他系統軟件的computer program。

* **Related parts of our lab**
  
  在本實驗中我們的目的是利用預先建好的kernel和rootfs來啟用Nitrogen6X的Linux系統，而實驗中的兩種booting過程都必須要先boot U-boot
  我們將安中U-boot到Nitrogen6X板子上的Flash memory，在安裝的過程中，我們會利用imx_usb_loader來跑U-boot，並利用這個U-boot來讀或寫從Micro SD card到Flash的U-boot binary。

* **Questions about the topic or our lab**