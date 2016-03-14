# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc. 

### Accelerometers
* **Introduction**  
 加速規可用以測量不同方向的加速度，又稱加速計、加速針、加速度傳感器、重力加速度傳感器。相對於遠距感測的裝置，它測量的是自身的運動。
加速規可用來測量重力，特別是使用於重量測定法的加速規上，這樣的裝置稱為重力計。加速規使用於慣性導引系統中。常見於現代汽車的安全氣囊系統上，可用來偵測碰撞發生時車輛突然的減速度。而加速規的廣泛使用使得自動化工業大幅降低成本。另外，也可利用不同位置量測到的不同重力加速度，來判斷物體的傾斜程度。
* **Related parts of our lab**  
 在本實驗中，我們會建構一個在Nitrogen6x板上的平台，上面有FRDM-KL25Z(另一個micro-controller board)，包含一個三軸加速規、一個觸控感測器，以及httpd servers，目的是能夠取得sensor所感測到的數據。因此在實驗中，我們會先讓Nitrogen6x板子與host linux做連結，再利用Nitrogen6x板子及其上的sensor做數據的擷取，最後利用AJAX/HTML5來顯示出我們擷取的數據。
* **Questions about the topic or our lab**

    什麼是httpd server?    

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 Web應用框架（Web application framework）或稱web framework，是一種電腦軟體框架，用來支援web application interface(API)、web resources及web serverices的開發。這種框架有助於減輕網頁開發時共通性活動的工作負荷，例如許多框架提供libraries for datapath access、templating frameworks以及session management等，可提昇程式碼的可再用性。
* **Related parts of our lab**  
 在本實驗中，我們須利用加速規來擷取數據之外，還需展示我們所擷取到的數據，而我們會將擷取到的數據顯示在動態網站上，因為我們要Programming APIs of serial protocols，所以需要web application framwork來進行支援。 
* **Questions about the topic or our lab**
 
  對於webapplication framwork的使用方式及應用還是有些不懂  