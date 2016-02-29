# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  
 Cross compiler是一個能在除原先運行的其他平台上創造可執行的code的一個compiler。cross compiler需要從一台機器編譯多個平台。平台可能無法讓編譯器運行，例如用於嵌入式系統的microcontroller，因為這些系統不包含任何操作系統。 
Tool chain是一組利用特定stages(例如GCC、binutils和glibc)連接的獨立software開發工具，其可能包含有其他特定程式語言的Debugger或compiler，而用於嵌入式系統時我們會將其稱為cross tool chain，因為所有的程式在host system上特定的結構上運行，但會製造在另一個結構上運行的binary code。

* **Related parts of our lab**  
 在本實驗中我們需要為Nitrogen6X安裝cross compiler。如果我們想在x86上compile為ARM所編寫的程式，我們就需要產生可執行ARM指令集的compiler，本實驗中，我們將會安裝ARM的cross compiler，他會用來處理非常多的程式包含kernel，在接下來的實驗也會用到。
* **Questions about the topic or our lab**

 因為嵌入式會在另一個裝置上運行，而這就需要用到cross compiler tool chain，所以我對於這部分的觀念沒什麼問題。   

### CMake
* **Introduction**  
 CMake為利用compiler independent方法來管理軟體建構過程的免費、開放的cross-platform，他被設計用來支持目錄層次結構和應用。CMake可以在我們選擇的編譯環境中使用原生的makefile和工作區。他可以處理in-place和out-of-place的建立，使source tree的建立以及cross-compilation能夠進行，其中一個關鍵的功能是在source tree外建立一個目錄樹，能確保建立的目錄移除後，source files不會受到影響。CMake可以locate可執行的文件和資料，這些location會存在cache中，而cache可利用圖形編輯器來編輯。

* **Related parts of our lab**  
 在本實驗中，我們利用Cmake來為OpenCV建立自動的cross-compile。我們會在extracted rootfs directory安裝ext3 image file和OpenCV，並在最後建立並安裝另外的ext3 image file(內含新的OpenCV)在Nitrogen6X版上做測試。

* **Questions about the topic or our lab**

 何謂cache?    