FPGA上でC++のソースコードをコンパイルして実行し、画像や映像に対して推論を行います。また、保存されている映像だけでなく、カメラで映している映像に対してリアルタイムで推論を行います。  

この手順では、VSCode(Visual Studio Code)というエディタでFPGA上のテキストを編集します。FPGAとの接続方法は読み進めると出てきます。（Vimを使える人はVSCode不要です）  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)このアイコンのついているコードはVSCodeで編集するという意味です。![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)（コンソール）という表示はVSCodeのコンソールに入力するという意味です。  
モデル変換で使用したMobaXtermを使用する場面もあります。  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)このアイコンのついているコマンドはMobaXtermのSSH接続したコンソールに一行ずつ入力してください。  

## 1. エイリアス設定
SSHコンソールでも以下のコマンドを入力すると、エイリアス（ショートカットのようなもの）を使えるようになります。  

![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
source ./aliases
```
（`source ./init260.sh`でも同じです）  

## 2. 画像推論
モデルをビルドします。FPGA上で`test_jpeg_yolov3.cpp`と`test_file_yolov3.cpp`をコンパイルしましょう。
SSHコンソールに以下のコマンドを入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3
（もしくはyolov3s）
./make.sh test_jpeg_yolov3.cpp
./make.sh test_file_yolov3.cpp
```
できる実行ファイルは拡張子無しの`test_jpeg_yolov3`と`test_file_yolov3`となります。

FPGAに接続したMobaXTermのSSHコンソールまたはVSCodeのターミナルに以下のコマンドを入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
xmutil listapps
xmutil unloadapp
xmutil loadapp kv260-benchmark-b4096
```
上記を実行して、ロードしてください。

画像に対して推論を行います。FPGAに接続したMobaXTermのSSHコンソールまたはVSCodeのターミナルに以下のコマンドを入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3
cp ~/data/COCO_mydata/val2017/000000020904.jpg .
./test_jpeg_yolov3 yolov3-416 000000020904.jpg
```
`~/data/COCO_mydata/val2017`ディレクトリのjpgファイル（上記の例では000000020904.jpg）をコピーして、`test_jpeg_yolov3`を実行しています。
すると、yolov3ディレクトリに0_000000020904_result.jpgが作られます。`ls`コマンドで確認できます。
VSCodeで、yolov3ディレクトリを開き、画像を開きます。
VSCodeのターミナルに以下のコマンドを入力すると、`~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3`ディレクトリが開きます。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
code ~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3
```
VSCodeまたはMobaXtermの左のファイル一覧で0_000000020904_result.jpgをクリックすると、推論結果の画像が表示されます。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c02fb4bc-f964-46a4-bb29-203b22e29adc)


## 3. 動画推論
ここではVART(Vitis-AI Runtime)ライブラリを使ったコードをコンパイルします（4.のコードはXilinxの提供するAPIを使うためソースコードレベルの変更が容易ではありません）。
FPGAに接続したMobaXTermのSSHコンソールまたはVSCodeのターミナルに以下のコマンドを入力します。  
** 注意 **
MobaXtermは貼り付けで行が折り返った時、同じ行に上書きしてしまいうまくいきません。以下のコマンドの２行目がうまくいかない時は手打ちでコマンドを入力してください。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/VART/yolov3
ln -s /usr/share/vitis_ai_library/models/yolov3-416/yolov3-416.xmodel yolov3-416.xmodel
./make.sh yolov3_video_series.cpp
```
make.shの結果、yolov3(１つ上のカレントディレクトリの名前）が実行ファイルとしてできます。  
動画推論を実行するため、次のコマンドをFPGAに接続したMobaXTermのSSHコンソールに入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
./yolov3 yolov3-416.xmodel ./video/adas.webm
```

<img width="511" height="274" alt="image" src="https://github.com/user-attachments/assets/452a7212-2f45-4ffd-9865-a8d6b7949eb0" />  

動画をアクティブにしてEscボタンまたはqボタンを押すと動画を閉じます。

## 4. 精度検証
精度は上記動画（adas.webm）の正解（Ground Truth）と、実際にyolov3で検出した結果とを比較して[mAP](https://qiita.com/Matcha_yu/items/f216cafe00d158bb22f1)という精度指標によって評価します。  
精度検証を行うには、yolov3のコードの中に動画検出結果をファイルとして保存する機能が必要で、yolov3_video_series.cppには予めそのコードが埋め込まれています。実際にコンパイルした結果を走らせると、同じディレクトリに検出結果の情報が入ったdetection_log.txtというファイルが保存されます。まず、このファイルをWSL2に転送します。WSL2から次のコマンドをタイプします。
`注：精度検証を行う場合は必ず動画を最後まで走らせてください。途中、ESCやqで抜けないでください`
  
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)  
```bash
cd /home/x-nics-kuroda/Vitis-AI2.5/adas-edge-eval/logs
scp root@192.168.1.100:/home/root/Vitis-AI/examples/VART/yolov3/detection_log.txt .
```
次にmAPの計算をします。
```bash
cd /home/x-nics-kuroda/Vitis-AI2.5/adas-edge-eval
python3 eval/eval_log.py logs/detection_log.txt
```
detection_log.txtは名前を自由に変えて、そのファイルを上記コマンドで指定すれば問題ないです。
WSL2のコマンドライン上に次のような結果が表示されるはずです。この場合、ログファイル名はdet_log_series.txtとしています。  
<img width="574" height="636" alt="image" src="https://github.com/user-attachments/assets/277e14e1-6357-4ea1-a9df-955113c123ad" />  
## ログの見方

### ログの項目

| 項目 | 意味 |
|---|---|
| **レコード数** | 検出を行ったフレーム（画像）の数。adas.webm は 1616 フレームから成ります。 |
| **NINFER** | 推論に用いたスレッドの数。series 版はスレッドを使わないので 1 です。 |
| **SHOW_EVERY** | 何フレームに 1 回表示するか。FPS を上げるために表示枚数を減らすことがあります。SHOW_EVERY=4 なら 4 フレームに 1 回表示します。 |
| **CAP** | スレッド版で、Read → Infer → Show の間に挟むキューに何枚まで溜められるか。 |

### 精度の指標

| 指標 | 意味 |
|---|---|
| **mAP_frame** | 各フレームの検出結果を、そのフレームの GT と照合した精度（モデル＋前後処理の精度） |
| **mAP_display** | 実際に表示された検出結果を、間引き・逆行を反映して照合した精度（実検出器の精度） |

**IoU** は、検出結果の Bbox と GT の Bbox の重なり具合です。大きいほどよく重なっています。

### mAP_display の計算方法

表示しなかったフレームでは、直前に表示した結果が画面に残っているとみなして GT と照合します。

**表示を間引いた場合（SHOW_EVERY=4）**

```
GT のフレーム  : 0 1 2 3 | 4 5 6 7 | 8 9 10 11 | 12 13 14 15 | ...
評価に使う結果 : 0 0 0 0 | 4 4 4 4 | 8 8  8  8 | 12 12 12 12 | ...
```

GT は毎フレーム変わりますが、評価に使う結果は、表示を飛ばしている間は変わりません。

> ※ この動画は、中身が 4 フレームに 1 回くらいしか切り替わらないため、SHOW_EVERY=4 の影響は小さめです。10 フレームに 1 回の表示では、10% 近く低下する場合もあります。

**表示順が逆転した場合**

```
表示の順番     : 0       | 4       | 12        | 8 (無効)    | 16          | 20
GT のフレーム  : 0 1 2 3 | 4 5 6 7 | 8 9 10 11 | 12 13 14 15 | 16 17 18 19 | 20 ...
評価に使う結果 : 0 0 0 0 | 4 4 4 4 | 4 4  4  4 | 12 12 12 12 | 16 16 16 16 | 20 ...
```

それまでに表示したフレームより前のフレーム（この例では 8）が後から表示された場合、その表示は無効になり、1 つ前に表示した結果（4）が評価に使われます。

### 棒グラフ（提出物）

実行後、次のような棒グラフがポップアップで表示されます。

- **mAP2** は car と person の AP の平均です。
- bicycle は高さ 12 ピクセル前後と非常に小さいため、今回は評価対象にしていません。

**この棒グラフは課題の提出物の 1 つです。スクリーンショットを保存して提出してください。**
<img width="1151" height="500" alt="image" src="https://github.com/user-attachments/assets/f8fe9213-77ea-437b-b870-7b6566c6d1cf" />  

## 5. VSCode接続
ここから本格的に高速化を行います。そのためにはFPGA上にあるソースコード等のファイルを編集する必要があります。  
ファイルを編集するにはVSCodeでSSHをし、FPGAに接続しましょう。私はVim使いになるんだ！という人は以下の手順は踏まなくても大丈夫です。  
タスクバーまたはスタートメニューからVSCode（Visual Studio Code）を立ち上げます。  
![スクリーンショット 2024-05-14 175228](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/d38f564a-52ed-4e9e-af23-2d8e09e87d44)  
VSCodeの左下の青いマーク![unnamed](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/7a881419-d21e-43d6-b892-3bbcd89e6129)をクリックして、以下のような画面を出します。  

![image](https://github.com/yutyan0119/utokyo-chipathon2023/assets/78634880/acd1aaa8-7504-4b53-bfc2-11a7925e308b)

ホストに接続する、を押します。ここで、「KV260」という選択肢があれば選択します。

KV260がない場合、または、KV260を選択しても接続できなかった場合は1番下のSSHホストを構成する...を押します。  SSH構成ファイルがいくつか出てくるので、1番上のものを選択します。SSH構成ファイルに以下のように追加します。既にKV260がある場合は違う部分を修正してください。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
Host kv260
  HostName 192.168.1.100
  User root
```
保存したらさっきと同じように、左下の青色矢印からホストに接続するを押し、kv260を選びます。

「KV260」を選択後、OSの選択が出てきたらLinuxを、パスワードを要求されたらパスワード（root）を入力してください。  
上記の作業でVSCodeでFPGA上のテキストを編集することができます。

VSCodeの右下側にターミナルを表示します。ターミナルが表示されていない場合は左上のメニューバー、または、メニューバーの・・・にある「ターミナル」を選択してターミナルのウインドウを表示します。  
例えば、`yolov3`ディレクトリを開きたい時はVSCodeターミナルに以下のコマンドを入力します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)（ターミナル）
```bash
code ~/Vitis-AI/examples/VART/yolov3
```

## 6.コード実装の理解
(1) 動画の読み込み  
(2) AIモデルのセットアップと実行  
(3)出力処理  
上記の処理は全て、先程コンパイルしたファイル`yolov3_video_subject1.cpp`で行っています。  
その中身をVSCodeで開いて見てみましょう。[このページ](https://github.com/takgto/utokyo-chipathon2023/wiki/yolov3_video_subject1.cpp%E6%A7%8B%E9%80%A0)で説明しています。  

## 7.USBカメラ接続
ここまでは保存されているビデオ画像を解析してきましたが、USBカメラを接続すると、カメラ映像をリアルタイムで解析できます。  
入力画像をUSBカメラからに変更する方法は[ここをクリック。](https://github.com/takgto/utokyo-chipathon2023/wiki/USB%E3%82%AB%E3%83%A1%E3%83%A9%E6%8E%A5%E7%B6%9A)

## 8.処理速度を早くする
### 機能改善のヒントは[ここをクリック。](https://github.com/takgto/utokyo-chipathon2023/wiki/%E7%99%BA%E5%B1%95%E8%AA%B2%E9%A1%8C%E3%82%A2%E3%82%A4%E3%83%87%E3%82%A2%E6%A1%88)