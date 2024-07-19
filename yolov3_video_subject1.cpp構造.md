`~/Vitis-AI/examples/VART/yolov3/yolov3_video_subject1.cpp`の説明です。  
ソースコードと見比べてください。  

## main関数 ##
以下の行から始まる関数です。まずこの関数が動作して他の関数を呼び出します。  
![20240719_0](https://github.com/user-attachments/assets/6e3200d6-c5d6-41f1-b295-ac0dc6a011fe) 
ベタ打ちで動画を読み出しています。`VideoCapture video`に動画をキャプチャしています。  
![20240719_1](https://github.com/user-attachments/assets/9dacec26-0cc5-496f-85d1-22f1886400e3)
`Mat frame`にYOLOV3処理後の画像が入ります。変数`imshow`で画像を表示しています。  
![20240719_2](https://github.com/user-attachments/assets/fe1f381c-7e66-4a16-ac9f-e78ede13ed82)
変数`start_time`に処理開始前の時刻を格納していて、変数`show_time`に画像表示後の時刻を格納しています。`show_time - start_time`が処理時間です。  
![20240719_3](https://github.com/user-attachments/assets/e3a7097f-4df6-4d49-8a40-adb6fc1d48fe)
`chrono::system_clock::now()`で時刻を取得できます。例として、以下の行で処理開始前の時刻を`start_time`に格納しています。
![image](https://github.com/user-attachments/assets/e53d1396-70e5-47d4-9664-e44179327e79)
コメントアウトされていますが各処理時刻を格納する変数があるので、コメントアウトを外すとそれぞれの処理にかかる時間が測れます。  
以下の行がコメントアウトの行です。`//`を行の最初に書くとその行がコメントアウトされてプログラムとして動作しません。  
![image](https://github.com/user-attachments/assets/eb182ea5-8e3d-4b48-beb8-86461e42f168)
`//`を削除すると動作するようになります。VSCodeではコメントアウトの行は緑色になります。  

## 関数runYOLO ##
以下の行から始まる関数です。この関数内でYOLOV3を処理しています。  
![20240719_4](https://github.com/user-attachments/assets/91fcd347-389e-44e0-a72c-1b84330f6afa)
setInputImageForYOLOを呼び出します。  
![image](https://github.com/user-attachments/assets/dc925e32-7111-4314-9fa8-dcdda23be05a)
この関数で画像をリサイズしています。
![image](https://github.com/user-attachments/assets/fe7a989e-a80e-41c4-a3c8-b45c3a7b3018)
post_processを呼び出します。  
![image](https://github.com/user-attachments/assets/fa8c3fdb-c8ad-4ee9-bcf0-0cb636cf21c6)
この関数でdetectとボックスの描画をしています。  
detect  


以下の関数は使用されていませんが、`yolov3_video_study.cpp`にあって、`main`関数に組み込めば使うことができます。  

## 関数readFrame ##
![image](https://github.com/user-attachments/assets/fdcf1ebe-11e6-4cf0-9b65-c2f2f5ba62be)
動画を読み出す関数です。  
fileNameのファイルを読み出してフレームの画像をoutに出力します。  

## 関数displayFrame ##
![image](https://github.com/user-attachments/assets/65e75ca3-9133-4ca0-a928-a61b34bc302f)
動画を表示する関数です。  
inに渡された画像を表示します。imshowが表示するコマンドです。  
