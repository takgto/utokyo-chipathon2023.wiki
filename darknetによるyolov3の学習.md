授業では学習済みのモデルを使います。自分でyolov3の学習を行う場合は以下の手順を参考にしてください。

## 1. darknetフォルダを自分のgoogle driveへアップロード  
各自に配布したPCのローカルドライブに保存されていますので、マイドライブへアップしましょう。
※ 40分ほど時間が掛かります。

## 2. Google Colaboratoryに接続し、ファイルからノートブックを新規作成する
※ 今回のNotebookは以下のgithubを参考にした。  
　　Yolo v4, v3 and v2 for Windows and Linux  
　　https://github.com/AlexeyAB/darknet

## 3. マイドライブをマウントする
Notebookに以下のコードを記載し実行する。
```bash
import os
from google.colab import drive

drive.mount('/content/drive')
```
```bash
%cd '/content/drive/MyDrive/darknet'
```
```bash
os.getcwd()
```

## 4. コンパイルする
```bash
!make
```

```bash
!chmod +x ./darknet
```

## 4. ランタイプを変更する
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/640a800c-5533-4eba-8ba9-3f15e974b0ea)  

## 5. 学習の実行
```bash
!./darknet detector train work/obj.data work/yolov3-608.cfg darknet53.conv.74 -dont_show
```
**全ての学習を行うためには３時間ほどかかる。**  

## 6. 学習結果の確認
/darknet/cahrt.png に学習結果がグラフ化されているので確認すること

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/26f82463-c4af-4196-99e8-f115e6301f69)

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/26f82463-c4af-4196-99e8-f115e6301f69)

入力が416×416より大きいサイズ(32の倍数)の場合、colabではmAPの計算は別途行う必要がある。

## 7. 学習結果の計算(入力が416×416より大きい時)
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/088447c4-09ea-4738-ba7d-9fe7f6ee0033)

出力の最後の方にmAPが表示される。
 calculation mAP (mean average precision)...  
detections_count = 107068, unique_truth_count = 8698  
class_id = 0, name = person, ap = 10.20%   	 (TP = 151, FP = 199)   
class_id = 1, name = bicycle, ap = 2.85%   	 (TP = 0, FP = 0)   
class_id = 2, name = car, ap = 16.41%   	 (TP = 246, FP = 179)   

 for conf_thresh = 0.25, precision = 0.51, recall = 0.05, F1-score = 0.08   
 for conf_thresh = 0.25, TP = 397, FP = 378, FN = 8301, average IoU = 32.82 %  

 IoU threshold = 50 %, used Area-Under-Curve for each unique Recall  
 **mean average precision (mAP@0.50) = 0.098192, or 9.82 %**  
Total Detection Time: 266 Seconds  