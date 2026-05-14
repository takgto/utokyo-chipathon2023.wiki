FPGA上でC++のソースコードをコンパイルして実行し、画像や映像に対して推論を行います。また、保存されている映像だけでなく、カメラで映している映像に対してリアルタイムで推論を行います。  

この手順では、VSCode(Visual Studio Code)というエディタでFPGA上のテキストを編集します。FPGAとの接続方法は読み進めると出てきます。（Vimを使える人はVSCode不要です）  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)このアイコンのついているコードはVSCodeで編集するという意味です。![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)（コンソール）という表示はVSCodeのコンソールに入力するという意味です。  
モデル変換で使用したUbuntu（Docker）のコンソールを使う箇所もあります。 
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)（Docker）このアイコンのついているコマンドはUbuntu（Docker）のコンソールに一行ずつ入力してください。  
MobaXtermを使用する場面もあります。  
![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)このアイコンのついているコマンドはMobaXtermのSerial接続したコンソールに一行ずつ入力してください。  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)このアイコンのついているコマンドはMobaXtermのSSH接続したコンソールに一行ずつ入力してください。  

## 1. MobaXtermでSerial接続
タスクバーまたはスタートメニューからMobaXtermを立ち上げSessionからSerialで接続します。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c46f1679-037d-4197-952a-7bdf8fae78b8)  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fd7adb80-15e5-4adc-a6e3-d284dd27f6d2)
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f49cff1b-727e-4ef1-9d71-755d0eb3125c)
COM4もしくはCOM7など、2つ見えているうちの小さいほうの番号のポートを選び、Speedは115200bps。    
もし小さいほうの番号のポートで接続できない場合は、大きいほうの番号のポートも試してみてください。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)アイコンのタブが開いたら、電源を接続します。  
すると、コンソールに文字が表示されます。`root@xilinx-kv260-starterkit-20221:~#`と出てきて表示が止まったら正常に起動しています。

ここで、ファイルを編集するためにVSCodeでSSHをし、FPGAに接続しましょう。私はVim使いになるんだ！という人は以下の面倒な手順は踏まなくても大丈夫です。  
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
VSCodeターミナルに以下のコマンドを入力します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)（ターミナル）
```bash
code /usr/share/vitis_ai_library/models/dpu_yolov3-608
```
新しいウィンドウでdpu_yolov3-608フォルダが開きます。`dpu_yolov3-608.prototxt`を開いてください。  
Vimで編集したい人は`/usr/share/vitis_ai_library/models/dpu_yolov3-608/dpu_yolov3-608.prototxt`を開いてください。 


`dpu_yolov3-608.prototxt`を以下のように変更します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
num_classes: 80
```
を  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
num_classes: 3
```
に変更して保存してください。

**注意  
ディレクトリ名とファイル名(拡張子なし)は一致させてください。
例えば、
`/usr/share/vitis_ai_library/models/my_dpu_yolov3`としたら、その下のファイル名は、
`my_dpu_yolov3.xmodel`, `my_dpu_yolov3.prototxt`, `md5sum.txt`, `meta.json`
とする必要があります。**

## 4. 画像推論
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
./test_jpeg_yolov3 dpu_yolov3-608 000000020904.jpg
```
`~/data/COCO_mydata/val2017`ディレクトリのjpgファイル（上記の例では000000020904.jpg）をコピーして、`testu_jpeg_yolov3`を実行しています。
すると、yolov3ディレクトリに0_000000020904_result.jpgが作られます。`ls`コマンドで確認できます。
VSCodeで、yolov3ディレクトリを開き、画像を開きます。
VSCodeのターミナルに以下のコマンドを入力すると、`~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3`ディレクトリが開きます。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
code ~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3
```
VSCodeまたはMobaXtermの左のファイル一覧で0_000000020904_result.jpgをクリックすると、推論結果の画像が表示されます。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c02fb4bc-f964-46a4-bb29-203b22e29adc)


## 5. 動画推論
ここではVART(Vitis-AI Runtime Library)を使ったコードをコンパイルします（4.のコードはXilinxの提供するAPIを使うためソースコードレベルの変更が容易ではありません）。
FPGAに接続したMobaXTermのSSHコンソールまたはVSCodeのターミナルに以下のコマンドを入力します。  
** 注意
MobaXtermは貼り付けで行が折り返った時、同じ行に上書きしてしまいうまくいきません。以下のコマンドの２行目がうまくいかない時は手打ちでコマンドを入力してください。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/VART/yolov3
ln -s /usr/share/vitis_ai_library/models/dpu_yolov3-608/dpu_yolov3-608.xmodel dpu_yolov3-608.xmodel
./make.sh yolov3_video_subject1.cpp
```
make.shの結果、yolov3(１つ上のカレントディレクトリの名前）が実行ファイルとしてできます。  
動画推論を実行するため、次のコマンドをFPGAに接続したMobaXTermのSSHコンソールまたはVSCodeのターミナルに入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
./yolov3 dpu_yolov3-608.xmodel ./video/adas.webm
```
もしVSCodeで動画が見えない場合はMobaXterm（ssh接続）で実行してください。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/01600ac4-6048-49df-b40a-587027e01052)

動画をアクティブにしてEscボタンまたはqボタンを押すと動画を閉じます。

## 6. 精度検証
以下でmAPを計算します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3
./test_file_yolov3 dpu_yolov3-608 val2017.txt
cd mAP
python3 main.py -na
```
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/d11f1e02-188c-427c-b7e7-82078d781888)
### 一番左の画像をキャプチャしてアップロードすること。

## 7.コード実装の理解
(1) 動画の読み込み  
(2) AIモデルのセットアップと実行  
(3)出力処理  
上記の処理は全て、yolov3_video_subject1.cppで行っています。  
その中身を見てみましょう。[このページ](https://github.com/takgto/utokyo-chipathon2023/wiki/yolov3_video_subject1.cpp%E6%A7%8B%E9%80%A0)で説明しています。  

## 8.USBカメラ接続
ここまでは保存されているビデオ画像を解析してきましたが、USBカメラを接続すると、カメラ映像をリアルタイムで解析できます。  
入力画像をUSBカメラからに変更する方法は[ここをクリック。](https://github.com/takgto/utokyo-chipathon2023/wiki/USB%E3%82%AB%E3%83%A1%E3%83%A9%E6%8E%A5%E7%B6%9A)

## 9.処理速度を早くする
### 機能改善のヒントは[ここをクリック。](https://github.com/takgto/utokyo-chipathon2023/wiki/%E7%99%BA%E5%B1%95%E8%AA%B2%E9%A1%8C%E3%82%A2%E3%82%A4%E3%83%87%E3%82%A2%E6%A1%88)