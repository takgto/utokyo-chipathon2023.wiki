`~/Vitis-AI/examples/VART/yolov3/yolov3_video_subject1.cpp`の説明です。  
ソースコードと見比べてください。  

## main関数 ##
![image](https://github.com/user-attachments/assets/2f7860a1-e487-48f7-83a9-e263dbe46abf)
ベタ打ちで動画を読み出しています。VideoCapture videoに動画をキャプチャしています。  
Mat frameにYOLOV3処理後の画像が入ります。imshowで画像を表示しています。  
start_timeに処理開始前の時刻を格納していて、show_timeに画像表示後の時刻を格納しています。show_time - start_timeが処理時間です。  
コメントアウトされていますが各処理時刻を格納する変数があるので、コメントアウトを外すとそれぞれの処理にかかる時間が測れます。  

## 関数runYOLO ##
![image](https://github.com/user-attachments/assets/f6dbc85c-62f3-4d34-841c-dfde010a3cfc)
この関数内でYOLOV3を処理しています。  
setInputImageForYOLOでリサイズしてpost_processでdetectしています。  


以下の関数は使用されていませんが、`yolov3_video_study.cpp`にあって、`main`関数に組み込めば使うことができます。  

## 関数readFrame ##
![image](https://github.com/user-attachments/assets/fdcf1ebe-11e6-4cf0-9b65-c2f2f5ba62be)
動画を読み出す関数です。  
fileNameのファイルを読み出してフレームの画像をoutに出力します。  

## 関数displayFrame ##
![image](https://github.com/user-attachments/assets/65e75ca3-9133-4ca0-a928-a61b34bc302f)
動画を表示する関数です。  
inに渡された画像を表示します。imshowが表示するコマンドです。  
