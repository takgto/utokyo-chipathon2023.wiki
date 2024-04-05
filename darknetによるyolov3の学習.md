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
```bash
%cd '/content/drive/MyDrive/darknet'
```bash
os.getcwd()

## 4. コンパイルする
```bash
!make

## 4. ランタイプを変更する
