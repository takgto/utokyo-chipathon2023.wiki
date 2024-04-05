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

