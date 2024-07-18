FPGA上でC++のソースコードをコンパイルして実行し、画像や映像に対して推論を行います。また、保存されている映像だけでなく、カメラで映している映像に対してリアルタイムで推論を行います。  
MobaXtermを使って、Serial（USBケーブル）やSSH（イーサケーブル）でPC-FPGA間で通信します。 MobaXtermの起動の仕方は読み進めると出てきます。  
![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)このアイコンのついているコマンドはMobaXtermのSerial接続したコンソールに一行ずつ入力してください。  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)このアイコンのついているコマンドはMobaXtermのSSH接続したコンソールに一行ずつ入力してください。  
また、VSCode(Visual Studio Code)というエディタでFPGA上のテキストを編集します。FPGAとの接続方法は読み進めると出てきます。（Vimを使える人はVSCode不要です）  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)このアイコンのついているコードはVSCodeで編集するという意味です。![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)（コンソール）という表示はVSCodeのコンソールに入力するという意味です。  
モデル変換で使用したUbuntu（Docker）のコンソールを使う箇所もあります。 
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)（Docker）このアイコンのついているコマンドはUbuntu（Docker）のコンソールに一行ずつ入力してください。

## 1. MobaXtermでSerial接続
タスクバーまたはスタートメニューからMobaXtermを立ち上げSessionからSerialで接続します。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c46f1679-037d-4197-952a-7bdf8fae78b8)  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fd7adb80-15e5-4adc-a6e3-d284dd27f6d2)
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f49cff1b-727e-4ef1-9d71-755d0eb3125c)
COM4もしくはCOM7など、2つ見えているうちの小さいほうの番号のポートを選び、Speedは115200bps。    

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)アイコンのタブが開いたら、電源を接続します。

## 2. IPアドレスなどを設定する
次のコマンドをMobaXtermのSerialコンソールに入力します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
source ./init260.sh
```
init260.shの中身は以下のようになっています。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/db736a38-9f52-4259-9bb8-76bdc307e75a)  
１行目でIPを指定しています。  
２行目以下でaliasを設定しています。  
例：  
$ yolov3s ＝ cd /home/root/Vitis-AI/examples/Vitis-AI-Library/samples/yolov3  
　　`yolov3s`入力でFPGAで推論するためのテストコードがあるディレクトリに移動します。  
$ model ＝ cd /usr/share/vitis_ai_library/models  
　　`model`入力で量子化したモデル（*.xmodel）が入っているディレクトリに移動します。  

Serialコンソールでこれらのaliasが使えるようになります。この後SSHでもFPGAに接続しますが、SSHコンソールで同じaliasを使いたい場合は、再度SSHコンソールのrootディレクトリ（init260.shがあるディレクトリ）で再度`source ./init260.sh`を入力します。  
または、`aliases`（rootディレクトリにあります）にもinit250.shの２行目以下が記載されているので、SSHコンソールで以下のコマンドを用いても同様のaliasが使えるようになります。  
  
![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
source ./aliases
```

Serialコンソールで以下のコマンドをタイプしてipが表示されることを確認する。  
  
![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
ifconfig
```
`eth0`の下に`inet 192.168.1.100`
もし含まれていない場合、イーサネットケーブル（水色）の接続を確認して、電源の抜き差しを行いもう一度kv260を立ち上げます。その後、もう一度`source ./init260.sh`を実行します。

## 3. FPGAで推論するための準備
まず、PCのIPアドレスを設定します。  
スタートメニューの「設定」から「ネットワークとインターネット」、「イーサネット」と進みます。
<img width="902" alt="スクリーンショット 2024-06-19 114622" src="https://github.com/takgto/utokyo-chipathon2023/assets/133295016/00b233b8-9f44-432b-b528-8fd1155de669">
「IP割り当て」、「IPv4アドレス」、「IPv4マスク」の右の「編集」からIPアドレスを手動で設定します。  
<img width="902" alt="スクリーンショット 2024-06-19 110402" src="https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e1f17d1b-73d2-47f6-b5f1-4d8405b8bdef">
<img width="902" alt="スクリーンショット 2024-06-19 113559" src="https://github.com/takgto/utokyo-chipathon2023/assets/133295016/b25725a0-8520-444b-9afd-69bd01f81fc1">
IPアドレス：`192.168.1.10`  
サブネットマスク」`255.255.255.0`  
（既に設定されていれば変更不要です）
「保存」をクリックして設定します。


IPアドレスを設定できたら、MobaXtermで新しいSessionを開き、SSH![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)で接続します。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c31b9fe7-4d63-45cc-82b4-e7c524ccfc75)
Remote hostに`192.168.1.100`を入力します。Specify usernameのチェックを入れて、空欄に`root`と入力します。  
OKをクリックしてSSHでFPGAに接続すると、パスワードを聞かれるのでrootと入力してください。  
  
**注意  
作業中にSSH接続が切れることがあります。その時はイーサケーブルを抜き差しして、Serialコンソールに`source ./init260.sh`を再度入力してください。**  

次のコマンドをMobaXtermのSSHコンソールに入力してディレクトリを生成します。  

![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd /usr/share/vitis_ai_library/models
mkdir dpu_yolov3-608
```

PCから今作ったディレクトリに`xmodel`, `md5sum.txt`, `meta.json` の3つを転送します。順調に作業が進んでいれば3つのファイルは`/workspace/yolov3-dlab/yolov3_quantized2`に存在しているはずです。
Ubuntuコンソール(Docker)に以下のように入力します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)（Docker）
```bash
cd /workspace/yolov3-dlab/yolov3_quantized2
scp dpu_yolov3-608.xmodel root@192.168.1.100:/usr/share/vitis_ai_library/models/dpu_yolov3-608
```
パスワードを聞かれるのでrootと入力してください。 **`md5sum.txt`, `meta.json` も同様に転送します。**    

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)（Docker）
```bash
scp md5sum.txt root@192.168.1.100:/usr/share/vitis_ai_library/models/dpu_yolov3-608
```
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)（Docker）
```bash
scp meta.json root@192.168.1.100:/usr/share/vitis_ai_library/models/dpu_yolov3-608
```  
  
次に、FPGA上で、dpu_yolov3-608ディレクトリにprototxtをコピーします。  
以下のコマンドをSSHコンソールに入力します。  

![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ./dpu_yolov3-608
cp ../yolov3_coco_416_tf2/yolov3_coco_416_tf2.prototxt dpu_yolov3-608.prototxt
```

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

動画をアクティブにしてEscボタンを押すと動画を閉じます。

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

## 8. USBカメラ接続
ここまでは保存されているビデオ画像を解析してきましたが、USBカメラを接続すると、カメラ映像をリアルタイムで解析できます。
まず、基板のUSBポートにUSBカメラを接続します。

VSCodeでFPGAに接続し、ターミナルに以下のコマンドを入力して~/Vitis-AI/examples/VART/yolov3フォルダを開きます。  
```bash
code ~/Vitis-AI/examples/VART/yolov3
```

`yolov3_video_study.cpp`のソースコードにカメラから映像を取得するコードを追加します。基にするソースコードをコピーし、ファイル名を例えば`yolov3_video_study_camera.cpp`等に変更してからコード編集すると安心です。  
はじめに、カメラの映像を取得する関数を追加します。capFrame関数はカメラ入力からフレームを取得する関数です。カメラ映像は640×480サイズにリサイズしてフレーム取得します。 
以下の関数を、main関数の上に記述してください。VSCodeで`main`を検索して探してください。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
void capFrame(concurrent_queue<imagePair>& out) {
    VideoCapture cap(0);//デバイスのオープン
    cap.set(cv::CAP_PROP_FRAME_WIDTH, 640);
    cap.set(cv::CAP_PROP_FRAME_HEIGHT, 480);

    start_time = chrono::system_clock::now();

    Mat frame; //取得したフレーム
    while (cap.read(frame))//無限ループ
    {
        auto pair = make_pair(idxInputImage++, frame);
        end_time =  chrono::system_clock::now();
        //cout << "\nread img time= " << 
        //	    std::chrono::duration_cast<std::chrono::milliseconds>(end_time - start_readtime).count() 
        //	    << " [mS]" << endl; 
        out.push(pair);
        //cout << "index=" << idxInputImage << "\n" << flush;
        //cout << "q size=" << queueInput.size() << "\n" << flush;
    }
    destroyAllWindows();
    exit(0);
}
```
次に、映像取得処理部分を修正します。readFrame関数（映像ファイルからフレームを取得する関数）を使用していた処理を追加したcapFrame関数に変更します。`readFrame`を検索して探してください。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
        thread(readFrame, argv[2], ref(fr)), 
```
この行を以下のように修正します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
        thread(capFrame, ref(fr)), 
```
最後に、映像入力を削除します。この修正はしなくてもカメラ画像を取得できますが、その場合は引数に不要な映像ファイル名が必要です。
上記のthreadの修正でargv[2]を使用する箇所は削除されているはずです。main関数で引数のチェックをしている箇所を削除すれば、引数を１つ（xmodelのファイル名のみ）にすることができます。
  
以下の行を削除します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
    // Check args
    if (argc != 3) {
        cout << "Usage of yolov3: ./resnet50 [model_file] [jpg image]" << endl;
        // #of images = batch size 
        return -1;
    }
```

代わりに、以下の行を追加します。  
  
![VSCode](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/8261d76f-0c53-4abe-8213-dd0550624f2d)
```bash
    // Check args
    if (argc != 2) {
        cout << "Usage of yolov3: ./resnet50 [model_file]" << endl;
        // #of images = batch size 
        return -1;
    }
```

作成したソースコードをコンパイルします。  
SSHコンソールに以下のコマンドを入力します。ファイル名は作成したファイル名を指定します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
cd ~/Vitis-AI/examples/VART/yolov3
./make.sh yolov3_video_study_camera.cpp
```
実行します。  
SSHコンソールに以下のコマンドを入力します。  
  
![SSH](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fb7e78bb-3fee-4cdb-bfa3-7563c85a1032)
```bash
./yolov3 dpu_yolov3-608.xmodel
```
項番5と同様に画像が表示されます。

### 機能改善のヒントは[ここをクリック。](https://github.com/takgto/utokyo-chipathon2023/wiki/%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%96%B9%E6%B3%95%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)