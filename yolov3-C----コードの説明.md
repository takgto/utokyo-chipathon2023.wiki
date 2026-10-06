ここで説明するC++コードは、Xilinx(現AMD)の`VART`(Vitis-AI Runtime)ライブラリを使用します。yolov3のC++コードは以下にあります。  
`kv260： ~/Vitis-AI/examples/VART/yolov3/`  
`WSL2：上 ~/Vitis-AI/examples/VART/yolov3/`   
これらコードではxmodelが必要です。  

## yolov3_video_series.cpp ##
画像の読み出し --> 前処理 --> 検出(yolov3) --> 後処理 --> 表示を順番に実行していきます。並列処理は行っていません。
## main関数 ##
以下の行から始まる関数です。まずこの関数が動作して他の関数を呼び出します。  
<img width="477" height="22" alt="image" src="https://github.com/user-attachments/assets/19c9475c-c668-4530-8177-d3c2232338cc" />  
まず、ビデオファイルをオープンします。  
<img width="606" height="96" alt="image" src="https://github.com/user-attachments/assets/5b2812fd-96dc-422e-9143-5932ade54e99" />  
whileループで、画像の読み出し --> 前処理 --> 検出(yolov3) --> 後処理 --> 表示 を繰り返し行います。前処理・検出・後処理はrunYOLO()が行います。  
if (is_shown){}で検出した画像を表示するかしないかのコントロールができます。SHOW_EVERY(上の方で#define)は何枚に1回表示するかを表し、１なら毎回表示、2ならwhileループの2回に1回表示します。  
表示は201行目でimshowが行います。runYOLO()の中でimgに結果（Bbox:Bounding box)が上書きされます。  
<img width="832" height="477" alt="image" src="https://github.com/user-attachments/assets/d3d989f1-f4b7-49be-bcaa-6409b1b6ffc0" />  

ループの始めの時刻：loop_startとループ終わりの時刻：206行目steady_clock::now()の差からFPSを算出します。  
<img width="811" height="98" alt="image" src="https://github.com/user-attachments/assets/9df3cb5c-6a4b-4309-8298-0841c682e408" />  

## 関数runYOLO ##
以下の行から始まる関数です。この関数内でYOLOV3を処理しています。  
<img width="697" height="150" alt="image" src="https://github.com/user-attachments/assets/d1ea8bea-f383-42ee-b5a9-80f9f3c5b11e" />  
  
runYOLOの中で元画像をYOLOv3の既定入力に合うようにresizeします。resizeのためsetInputImageForYOLO()とsetInputPointer()の2種類を用意しており、定数Lbox_on（上の方で#defineされている）で切り替えられます。両関数で得られる変換後の画像の例を以下に示します。setInputImageForYOLO()ではアスペクト比を固定したまま、416×416の画像に変換しています。また両関数とも後半で8ビット量子化を行っています。
<img width="726" height="252" alt="image" src="https://github.com/user-attachments/assets/0e32fe02-5ba3-41e5-a098-9eade9f1d795" />
<img width="597" height="57" alt="image" src="https://github.com/user-attachments/assets/7a8c4c02-80dc-4851-956d-35cf2c17d968" />  

次はDPUを起動するステップです。118-127行目までは起動に必要な変数とメモリ領域の確保です。ここは通常変更の必要はありません。  
DPUはKV260の場合、１つしかないので他のタスクが使っているとrunner->wait()で終わるまで待って実行されます。  
<img width="912" height="267" alt="image" src="https://github.com/user-attachments/assets/afb046cb-bec9-4115-a75b-61ba9cf8225e" />  
runYOLO()の最後の2行で、検出したBboxの情報(results)を元に入力画像上にBboxをClassに基づいた色で描きます。
<img width="657" height="58" alt="image" src="https://github.com/user-attachments/assets/c2da1fea-15fc-4e70-b907-f490a17e0e19" />  

## yolov3_video_series_prof.cpp ##
yolov3_video_series.cppにプロファイリング用のコードを付け足したコードです。プロファイリング用コードの詳細はcpp-labの[演習4-2](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/ex04_measure.ipynb#scrollTo=ex04_measure_06)で詳しく学べます。他にmAP計測用のコード（#define SAVE_LOG 1でON）も含まれていますが、ここではプロファイリンクについて説明します。  
class Profilerはプロファイリングのためのclassです。Profilerの定義の後にグローバルとしてインスタンスを作っています。  
<img width="663" height="37" alt="image" src="https://github.com/user-attachments/assets/f718d11c-eb93-4fa0-bdf4-735952a5cdc8" />  
main()に追加されたプロファイリングでコードです。  
<img width="652" height="835" alt="image" src="https://github.com/user-attachments/assets/2f47682e-f46d-4bd1-8151-2b832934d2b9" />  
runYOLO()に追加されたプロファイリング用コードです。
<img width="676" height="441" alt="image" src="https://github.com/user-attachments/assets/48d66908-c348-45a6-af61-54fddb4b9504" />  
以下はKV260での実行結果の例です。使うモデルや条件によって結果は異なります。なお、動画再生中に中断してもそれまで再生したフレーム数による統計処理結果が表示されます。
<img width="585" height="200" alt="image" src="https://github.com/user-attachments/assets/92b31e41-d525-4d66-8f98-3b34779215b0" />  

## yolov3_video_study.cpp ##
本コードでは高速化のため、並列処理を行うスレッドを使っています。スレッドとその使用方法については演習形式で[cpp-lab](https://github.com/takgto/cpp-lab)に詳しい解説があります。
コードの最初のコメント部分をよく読んでください。
<img width="633" height="557" alt="image" src="https://github.com/user-attachments/assets/eb4075d7-a066-4b0b-b25b-94de576ccd6f" />  
コードには、プロファイリングのコードとmAP測定用のコードが埋め込まれており、#define PROFILE 1、#define SAVE_LOG 1、でそれぞれ有効になります。そのため、変更して良い部分と変更してはいけない部分（[DO NOT MODIFY] で囲まれた部分）があるので注意してください。またプロファイリングは、yolov3_video_series_profとは違ってもっと簡略化されたものです。  
まずmain()関数です。  
<img width="752" height="723" alt="image" src="https://github.com/user-attachments/assets/6fcb8f8d-33ec-4c24-878e-e9315e2968fd" />  
yolov3_video_seriesと違って、スレッドを４本立てており、内2本はrunYOLO（#define NINFER 2)、他はreadFreme()、displayFrame()です。スレッド間のやりとりは、ConcurrentQueue q1:Read→Infer、q2:Infer→Showを使っています。ConcurrentQueueではQueueの読み書きでConflictが避けられる仕組みを備えています(cpp-lab [演習4-2](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/ex04_measure.ipynb#scrollTo=ex04_measure_06)参照）。SAVE_LOGのフラグを立てるとプロファイリング結果の表示とmAP測定用データのログ（detection_log.txt）を実行ディレクトリと同じディレクトリに保存します。関数save_log()とreport()はなるべく変更しないでください。特にsave_log()の出力であるdetection_log.txtはmAP測定用に使いますので注意が必要です。  
PROFILE=1, SAVE_LOG=1での実行結果の一例を示します。SAVE_LOG=1にした場合は動画再生を途中で止めず、最後まで再生してください。
<img width="955" height="122" alt="image" src="https://github.com/user-attachments/assets/62577344-91bc-4785-a14c-fdfe89f15460" />  
結果の解釈の仕方はcpp-lab [演習4-4](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/ex04_measure.ipynb)が参考になります。

## yolov3_video_series_tiny, yolov3_video_study_tiny ##
ファイル名の最後が*_tiny.cppとなっているコードは、ネットワークモデルがyolov3の*.cppに対し、ネットワークモデルをyolov3-tinyであることを示しています。yolov3とyolov3-tinyのネットワーク構造については、cnn事前問題集の[5章](https://colab.research.google.com/github/takgto/chipathon_homework/blob/main/cnn/cnn_homework.ipynb)に詳しく記述しています。コードに関連する大きな違いは出力解像度です。yolov3では13×13・26×26・52×52 の3つの解像度で出力するのに対し、yolov3-tinyでは13×13・26×26の２つのみです。なので小さい物体の検出精度はyolov3-tinyにすると低下します。  
次はコードの比較です。出力配列の個数、ポインタの数が異なります。
<img width="887" height="780" alt="image" src="https://github.com/user-attachments/assets/fc16c4ba-797e-4d26-b158-1a9df98d6eed" />  
<img width="950" height="647" alt="image" src="https://github.com/user-attachments/assets/835e8943-f092-4d60-b200-e31283ab98ea" />  


