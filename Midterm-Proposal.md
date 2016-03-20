# Midterm proposal 
### Title
無人車探測及3D影像建構

### Objective
期中:利用三軸加速器來模擬操作載具並嘗試利用webcam達到3D影像的建構，架構網頁，使得模擬的情形及數據可以顯示在網頁上讓我們與實際做比對。
期末:實際加上載具，例如車子，以觀察實際的情形，並了解更多環境資訊，若有必要可能會加上超音波探測以判斷環境中物體的距離並避開障礙物。  

### List of software or hardware components   
* webcam
* Nitrogen6x
* 三軸加速器
* HTML 5
* Ubuntu
* 載具(車子)  
* OpenCV

### Schematic or flow diagram of your system
我們先利用鏡頭來捕捉周圍的影像，並利用OpenCV做影像分析，建構周圍影像後，再回傳到client端，利用HTML5架構網站並在網站上顯示建構及模擬的情形，而車子行走過程中可能會遭遇障礙物，此時可利用超音波判斷並避開。
    