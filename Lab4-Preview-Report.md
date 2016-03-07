# Lab4 Preview Report 
### Topics
* Network file systems 

### Network file systems
* **Introduction**  
    Network file systems是由Sun Microsystems於1984年開發的一個distributed file system協議，讓在客戶端電腦的使用者可以進入計算機網路的文件多過於在local storage的。Network file systems和其他的協議類似，建立在Open Network Computing Remote Procedure Call (ONC RPC) 系統上。Network file systems是一套定義在Request for Comments (RFC)的開放標準，讓任何人都能履行協議。最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。所以我們也可以將他看做是一個檔案伺服器(file server)。 
* **Related parts of our lab**  
 在本實驗中我們將會建立NFS sever並啟動NFS輸出目錄，並用此目錄作為我們Nitrogen6x板子的root file system，再以NFS來boot Nitrogen6x。我們會再次用U-boot來boot Nitrogen6x，接著利用kermit來登入Nitrogen6x，再控制板子上的相機，可藉由拍照及影片的方式來驗證我們的實驗成果。
* **Questions about the topic or our lab**
    
    何謂distributed file system?