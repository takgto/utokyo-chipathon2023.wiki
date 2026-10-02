`kv260： ~/Vitis-AI/examples/VART/yolov3/yolov3_video_series.cpp`　<-- こちらを自分なりに変更する。  
`WSL2：上 ~/Vitis-AI/examples/VART/yolov3/yolov3_video_series.cpp` <-- こちらは変更しない。  
の説明です。  
ソースコードと見比べてください。  

## main関数 ##
以下の行から始まる関数です。まずこの関数が動作して他の関数を呼び出します。  
<img width="477" height="22" alt="image" src="https://github.com/user-attachments/assets/19c9475c-c668-4530-8177-d3c2232338cc" />  
まず、ビデオファイルをオープンします。  
<img width="606" height="96" alt="image" src="https://github.com/user-attachments/assets/5b2812fd-96dc-422e-9143-5932ade54e99" />  
画像の読み出し --> 前処理 --> 検出(yolov3) --> 後処理 --> 表示 を繰り返し行います。前処理・検出・後処理はrunYOLO()が行います。表示は201行目でimshowが行います。runYOLO()の中でimgに結果（Bbox)が上書きされます。  
<img width="832" height="477" alt="image" src="https://github.com/user-attachments/assets/d3d989f1-f4b7-49be-bcaa-6409b1b6ffc0" />  
ループの始めの時刻：loop_startとループ終わりの時刻206行目steady_clock::now()の差からFPSを算出します。  
<img width="811" height="98" alt="image" src="https://github.com/user-attachments/assets/9df3cb5c-6a4b-4309-8298-0841c682e408" />
`show_time - start_time`が処理時間です。  
![20240719_3](https://github.com/user-attachments/assets/e3a7097f-4df6-4d49-8a40-adb6fc1d48fe)
`chrono::system_clock::now()`で時刻を取得できます。例として、以下の行で処理開始前の時刻を`start_time`に格納しています。
![image](https://github.com/user-attachments/assets/e53d1396-70e5-47d4-9664-e44179327e79)
コメントアウトされていますが各処理時刻を格納する変数があるので、コメントアウトを外すとそれぞれの処理にかかる時間が測れます。  
以下の行がコメントアウトの行です。`//`を行の最初に書くとその行がコメントアウトされてプログラムとして動作しません。  
![image](https://github.com/user-attachments/assets/eb182ea5-8e3d-4b48-beb8-86461e42f168)
`//`を削除すると動作するようになります。VSCodeではコメントアウトの行は緑色になります。  
`cout`を使うとコンソールに値や文字を表示できます。以下のように記述します。  
![image](https://github.com/user-attachments/assets/8ced3794-e691-4975-ba85-2116bb326519)

## 関数runYOLO ##
以下の行から始まる関数です。この関数内でYOLOV3を処理しています。  
![20240719_4](https://github.com/user-attachments/assets/91fcd347-389e-44e0-a72c-1b84330f6afa)
`setInputImageForYOLO`を呼び出します。  
![image](https://github.com/user-attachments/assets/dc925e32-7111-4314-9fa8-dcdda23be05a)
この関数で画像をリサイズしています。
![image](https://github.com/user-attachments/assets/fe7a989e-a80e-41c4-a3c8-b45c3a7b3018)
`post_process`を呼び出します。  
![image](https://github.com/user-attachments/assets/f6d26490-c24a-41a1-9296-f7aa7784700c)
この関数で物体検出と検出ボックスの描画をしています。  
![image](https://github.com/user-attachments/assets/ce406a18-2be8-453e-a01c-6a56331064b2)
物体検出は以下のコードで行っています。detect関数で物体検出して`boxes`に格納しています。  
![image](https://github.com/user-attachments/assets/d9d56834-aaf8-4aa9-812c-a99912bba8e7)
検出ボックスを元の画像に上書きして描画します。
![image](https://github.com/user-attachments/assets/8548fb31-bb40-4a81-963f-795dafc7b64d)
.  
.  

以下の関数は使用されていませんが、`yolov3_video_study.cpp`にあって、`main`関数に組み込めば使うことができます。  

## 関数readFrame ##
![image](https://github.com/user-attachments/assets/c084aee3-0b45-4849-aa04-7f4f8dbaf653)
動画を読み出す関数です。  
`fileName`のファイルを読み出してフレームの画像を`out`に出力します。  

## 関数displayFrame ##
![image](https://github.com/user-attachments/assets/5d8a9335-67b9-4887-b125-d8cba542790a)
動画を表示する関数です。  
`in`に渡された画像を表示します。`imshow`が表示するコマンドです。  
