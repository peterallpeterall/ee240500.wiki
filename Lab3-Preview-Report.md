# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  
 Cross compiler是一個能在除原先運行的其他平台上創造可執行的code的一個compiler。crodd compiler需要從一台機器編譯多個平台。平台可能無法讓編譯器運行，例如用於嵌入式系統的micro controller，因為這些系統不包含任何操作系統。 
Tool chain是一組利用特定stages(例如GCC、binutils和glibc)連接的獨立software開發工具，其可能包含有其他特定程式語言的Debugger或compiler，而用於嵌入式系統時我們會將其稱為cross tool chain，因為所有的程式在host system上特定的結構上運行，但會製造在另一個結構上運行的binary code。

* **Related parts of our lab**  
 在本實驗中我們需要為Nitrogen6X安裝cross compiler。如果我們想在x86上compile為ARM所編寫的程式，我們就需要產生可執行ARM指令集的compiler，本實驗中，我們將會安裝ARM的cross compiler，他會用來處理非常多的程式包含kernel，在接下來的實驗也會用到。
* **Questions about the topic or our lab**
 contents   

### CMake
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents    