LLMをMKUBOS上で動作させます。  

以下のサイトを元にしています。LLMの説明や実装方法等の解説もあるので、参考にしてください。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  

swanは、上記サイトの著者が作成した言語モデル（LLM）です。実行すると、英語で物語を作ってくれます。  
KV260上で動作させることができますが、KV260はリソースが少なく、改善が難しいです。そこで、リソースのより大きいMKUBOSに実装したいのですが、KV260とMKUBOSは乗っているFPGAや基板の配置が異なります。ここではMKUBOSにswanを実装する方法を示します。  
FPGAに実装して実行すると、PCで行った場合と比べてかなり遅いです。実行すると最後に動作速度が表示されるので、できるだけ早くなるように改善してみてください。  

TAに「MKUBOS上でswanを動かしたい」と伝えてもらえたら、MKUBOSの基板とUSBをお渡しします。  
USBに必要なファイルとVitis 2022.2が入っています。  

以下の作業を進めていくと、PCによってはライブラリが足りなくてエラーが出たり止まったりします。その時は以下のページに解決方法があるかもしれません。  
[MKUBOS swan 解決策メモ](https://github.com/takgto/utokyo-chipathon2023/wiki/MKUBOS-swan-%E5%AF%BE%E7%AD%96%E3%83%A1%E3%83%A2)  
解決策がなかったり分からなかったりしたらTAを呼んで訊いてください。  

## 1. Vitis 2022.2をマウントする
MKUBOS swanのプラットフォームはバージョンが2022.2のVitisとVivadoで作られています。PCに入れているのは2022.1なので、このままではビルドできません。  
MKUBOSと一緒に渡したUSBにVitisとVivadoの2022.2が入っているので、これをマウントして動かします。マウントすると2022.1は起動できなくなります。  
### 1.1 WSLにUSBを認識させる
Windows PowerShellを管理者権限で起動します。検索窓にPowerShellと入れると出てくるので、右クリックメニューから[管理者として実行]を選びます。  
「このアプリがデバイスに変更を加えることを許可しますか？」と聞かれるので、[はい]をクリックしてください。  
コマンドプロンプトが表示されたら、以下のコマンドを入力します。  

![PowerShell](https://github.com/user-attachments/assets/832ebcc6-7d6a-4daf-b3f8-4c8ecde1bb02)
```bash
Get-Disk
```
すると、以下のような表示が出てきます。  

![getdisk](https://github.com/user-attachments/assets/3b85f0f4-a8c6-41ef-9903-59debcfc35a7)
Total Sizeが1TB近いメモリのNumberを確認してください。画像では`1`です。  
確認出来たら、以下のコマンドを入力します。  

![PowerShell](https://github.com/user-attachments/assets/832ebcc6-7d6a-4daf-b3f8-4c8ecde1bb02)
```bash
wsl --mount \\.\PHYSICALDRIVE1 --bare
```
もし、確認したNumberが`1`以外の場合は上記のコマンドの`1`のところを該当の番号にしてください。  

### 1.2 WSLのtoolsディレクトリにUSBをマウントする
ここからは、WSLに入力します。  
まず、以下のコマンドを入力します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
lsblk
```
すると、以下のような表示になります。  
![lsblk](https://github.com/user-attachments/assets/ad4522db-1e5f-45f3-99fa-94837258da81)  
SIZEが1TB近いメモリのNAMEを確認します。この場合は`sde1`となっています。  

以下のコマンドでtoolsディレクトリにUSBをマウントします。これにより、toolsディレクトリを見ると元のtoolsの中身の代わりにUSBの中身が見えるようになります。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo mount /dev/sde1 /tools 
```
確認したNAMEが`sde1`以外だった場合は、`sde1`のところを確認したNAMEに差し替えてください。  

次に、以下のコマンドでスワップを有効にします。Vivadoの安定動作に必要です。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo swapon /tools/swapfile
```

これで、USBのマウントが完了しました。  

USBから必要なディレクトリをコピーします。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)

```bash
cp -r /tools/mkubos_swan ~
```

### 1.3 Vivado、Vitisの設定ファイルを読み込む
VivadoとVitisの設定ファイルを読み込みます。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
source /tools/Xilinx/Vivado/2022.2/settings64.sh
source /tools/Xilinx/Vitis/2022.2/settings64.sh
```

`vitis &`のコマンドで立ち上がるVitisがバージョン2022.2になりました。Vitis起動時の表示を確認してください。  

PCの電源を落とすと、マウントが解除になります。もし電源を落とさずにマウントを解除したい時は以下のコマンドを入力してください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo umount /tools
```
マウントを解除した後Vitis 2022.1を起動したい場合は、2022.1ディレクトリの`settings64.sh`を読み込む必要があります。WSL起動時に自動で読み込んでいるので、WSLを再起動すれば2022.1が起動します。  

## 2. ファイルを準備する
作業はUbuntu(WSL2)で行います。Dockerの起動は不要です。

`mkubos_swan`ディレクトリには以下の２つのファイルが入っています。
* カスタムプラットフォーム用パッケージ`mkubos-swan-pkg.tar.gz`
* デバイスツリー`swan.dtbo`

`.tar.gz`ファイルは以下のように`tar`コマンドで解凍します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
tar -zxvf mkubos-swan-pkg.tar.gz
```
解凍すると、`software-component`ディレクトリが出てきます。ディレクトリの名前を`mkubos_custom_pkg`にリネームします。  

`mkubos_custom_pkg`ディレクトリに移動して、権限を付与します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd mkubos_custom_pkg
sudo chmod u+x sdk.sh
```

以下のコマンドを実行して、`sysroot`ディレクトリを生成します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
./sdk.sh -d .
```
途中で「続けますか？」と聞いてくるので`y`と答えてください。  

## 3. swanのクローン
以下のコマンドでswanをクローンします。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd ~/mkubos_swan
git clone https://github.com/turingmotors/swan.git
```

swanがクローンできなかった時は、USBに`swan`ディレクトリがあるのでコピーして使ってください。  

`swan`ディレクトリに移動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd swan
```
swanのREADMEにある、以下のコマンドを使用して`model`ディレクトリを作ってください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
mkdir model
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin
```

`wget`コマンドが正常に動かなかった時は、USBに`model`ディレクトリがあるのでダウンロードして使ってください。  

## 4. swan（LLM）をPCで試す。
まずは、自分のPC上でswanが動作するか確認します。  
WSLのコマンドラインに、以下のコマンドを１行ずつ入力して、`make`ファイルを作成後、swanを実行してみてください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)  
```bash
cd swan
mkdir build && cd build
cmake ..
make
cd ..
./build/swan
```

swanのソースコードの内容についてはここでは触れません。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
最初にも示したこのサイトに詳細が書かれているので読んでみてください。  

## 5. Vitis起動
`vitis &`でVitisを起動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
vitis &
```

## 6. カスタムプラットフォームを作る
カスタムプラットフォームを作ります。
ワークスペース ディレクトリとして[Browse...]ボタンをクリックして`mkubos_custom_pkg`ディレクトリを選択します。  
[Launch]ボタンをクリックします。  

新しいプラットフォーム プロジェクトを作成します。  
[Create platform project]または[File] → [New] → [Platform Project] をクリックし、プラットフォーム プロジェクトを作成します。  
![Image](https://github.com/user-attachments/assets/6ee5c43a-8a2d-455a-8734-abfcc46c9487)  
[Platform project name:]にプロジェクト名を入力します。この例の場合、「mkubos_custom」と入力します。[Next] をクリックします。  
[Platform] ページで次を実行します。  
[XSA File:]の[Browse] ボタンをクリックし、mkubos_cutom_pkgディレクトリにあるsystem_wrapper.xsa を選択します。  
[Operating system:]を [linux] に設定します。  
[Processor:]を [psu_cortexa53] に設定します。  
[Architecture:]を [64-bit] に設定します。  
[Generate boot components]: オフ。ここでは、PetaLinux で生成されたブートコンポーネントを使用します。  
[Finish] をクリックします。  

[mkubos_custom]タブの左側の[linux on psu_cortexa53]をクリックします。  

[mkubos_custom]タブの右側の次の３つの項目で、以下のようにファイルおよびディレクトリを選択します。  
* [Bif file]の[Browse]ボタンの横の下向きの黒い三角アイコンをクリックして、[Generate BIF] を選択します。  
![Image](https://github.com/user-attachments/assets/ab62b1eb-1816-430c-adc5-ed137b8c4520)  
* [Boot Components Directory]の[Browse]ボタンを押して、`mkubos_custom_pkg/pfm/boot`を選択し、[Open] をクリックします。  
![Image](https://github.com/user-attachments/assets/92bd61b2-5ec8-47d2-b642-e76202232c2e)  
* [FAT32 Partition Directory]の[Browse]ボタンを押して、`mkubos_custom_pkg/pfm/sd_dir`を選択し、[Open] をクリックします。  
![Image](https://github.com/user-attachments/assets/1cbb4e39-6841-465b-ace9-c514e3455efd)  

[Explorer]タブで [mkubos_custom]と書いてあるところを触り、[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてプラットフォームを生成します。  
下の方にある[Console]に「Build Finished」と表示されたら成功です。  
このVitisは閉じても大丈夫です。  

## 7. swanアプリケーションプロジェクトを作る
いよいよFPGAのプロジェクトを作成します。  
コンソールを開きます。  
`mkubos_swan`ディレクトリにアプリケーションプロジェクト用のディレクトリを作ります。同じ名前ですが、`mkubos_swan`がいいのではないかと思います。他の名前でもいいです。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd ..
mkdir mkubos_swan 
cd mkubos_swan
```

`mkubos_swan`ディレクトリで、Vitisを起動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
vitis -workspace .
```
Vitisが起動したら、まず`Add Custom Platform`を選択します。  
![Image](https://github.com/user-attachments/assets/0ad12d67-ee51-4816-9eb1-a9fb65bfd230)  
`＋`ボタンを押して、`mkubos_custom_pkg/mkubos_custom`ディレクトリに移動して、`Open`を押します。`OK`を押して閉じます。  

`Create Application Project`を選択します。  
![Image](https://github.com/user-attachments/assets/3dcfcfcd-5a61-4cc8-b3be-40fa1860af82)  
先程追加したプラットフォームの`mkubos_custom`を選択して`Next`をクリックします。  
![image](https://github.com/user-attachments/assets/0e9df052-126b-4675-b8f4-f3923be40725)  
[Application Project Name]に「swan」と打ちます。この時、[System project name]は自動的に[swan_system]になります。確認できたら`Next`を押します。  
`Sysroot Path`の[Brouse...]ボタンを押して、配布したディレクトリにある`mkubos_custom_pkg/sysroots/cortexa72-cortexa53-xilinx-linux`を選択してください。`Root FS`、`Kernel Image`は空欄で大丈夫です。入力できたら`Next`を押します。  
`Empty Application`を選択して`Finish`を押します。  

## 8. ビットストリームをビルドする
左上の[Explorer]から[swan_kernels/src]を右クリックし、[Import Sources]を選択します。すると選択ウィンドウが開くので、[Browse…]で`~/mkubos_swan/swan/src`ディレクトリを選択し[Open]をクリックします。ソースファイルが表示されるので、`kernel_*.cpp`と名前の付くファイルのチェックボックスを選択して、[Finish]をクリックします。  
![image](https://github.com/user-attachments/assets/c7df0553-8409-413d-be22-bce3f99cf8ae)  
すると[swan_kernels/src]にファイルを追加されます。左上の[Explorer]から[swan_kernels/swan_kernels.prj]をダブルクリックして表示される[swan_kernels]タブの丸いアイコンの[Add Hardware Functions]を押します。  
![Image](https://github.com/user-attachments/assets/b4812709-5caf-406b-a445-bfa244f95401)  
`kernel_*`と名の付く関数を選択して、[OK]をクリックします。  
![image](https://github.com/user-attachments/assets/a06f2265-320e-45f7-b430-82c625180789)  
![image](https://github.com/user-attachments/assets/a69fec0b-3b45-4c83-8c73-ec3db6b848b7)  
カーネル関数を指定出来たら、左上の[Explorer]の[swan_system_hw_link/swan_system_hw_link.prj]をダブルクリックします。[swan_system_hw_link]タブが開くので、右上の[Active build configuration]を[Hardware]に変更して、[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてビットストリームのビルドを開始します。これには数十分掛かります。  
ビルドが完了すると、[Console]に「Build Finished」と表示されて、[swan_system_hw_link/Hardware]以下に`binary_container_1.xclbin`が生成されています。これがビットストリームです。  
もし、「Build Finished」と表示されず、左上の[Explorer]の[swan_system_hw_link]ディレクトリに×が出ている時は、[swan_system_hw_link]ディレクトリを右クリックして、[Clean Project]を選択して、途中ファイルを削除してください。その後、再度[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてみてください。  

## 9. ホストプログラムをビルドする
左上の[Explorer]で、[swan/src]を右クリックし、[Import Sources]を選択します。[Brouse...]をクリックして`~/mkubos_swan/swan/src`ディレクトリを選択し[Open]をクリックします。ソースファイルが表示されるので、今度は`kernel_*`以外のファイルのチェックボックスを選択して、[Finish]をクリックします。  
![image](https://github.com/user-attachments/assets/7a8ca52c-71c8-4d78-b25b-bd82832f4ccb)  
左上の[Explorer]の[swan/swan.prj]をダブルクリックした後、[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてホストプログラムをビルドします。  
ビルドが完了すると、[Console]に「Build Finished」と表示されて、[swan/Hardware]以下に実行ファイル`swan`が生成されます。  

## 10. MKUBOSに各種ファイルを転送する
MKUBOSとPCを接続します。シリアルとイーサネットのポートがあるので授業用のPCと接続してください。  
以下の写真を参考にしてください。  
![Image](https://github.com/user-attachments/assets/f53744d9-0520-461c-9dc7-0850116e2cd4)  

MKUBOSの基板には、既にSDカードイメージが書き込まれているSDカードが入っているので、電源を入れるとそのカードからブートします。  
電源のスイッチを入れると基板のLEDが点灯してFPGAのファンが回ります。  

scpコマンドを用いて、MKUBOSに以下のファイルを転送します。  
* `~/mkubos_swan/mkubos_swan/swan/Hardware/swan`
* `~/mkubos_swan/mkubos_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin`を`binary_container_1.bin`にリネームしたもの
* `~/mkubos_swan/swan.dtbo` (USBにあったファイル)
* `~/mkubos_swan/swan/model`ディレクトリ

MobaXtermを起動して、まずシリアルでログインします。  
ログインID：petalinux
パスワード：petalinux

以下のコマンドをMKUBOSのシリアルコンソールに入力して、IPアドレスを指定します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
sudo ifconfig eth0 192.168.1.101 netmask 255.255.255.0 up
```

これで、イーサネットでPCとMKUBOSを接続できます。  
転送には以下のコマンドを使ってください。ファイルのパスが異なる場合は適宜変更してください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
scp swan/Hardware/swan petalinux@192.168.1.101:~
scp swan_system_hw_link/Hardware/binary_container_1.xclbin petalinux@192.168.1.101:~/binary_container_1.bin
scp ../swan.dtbo petalinux@192.168.1.101:~
scp -r ../swan/model petalinux@192.168.1.101:~
```

## 9. MKUBOSにswanハードウェアを生成する
以下のコマンドを使ってハードウェアを生成します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
sudo fpgautil -b binary_container_1.bin -o swan.dtbo
```
![image](https://github.com/user-attachments/assets/a9179a68-6764-44be-8572-262e057c41b4)  


## 10. swan on FPGAを実行する
以下のコマンドでswanを実行します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
./swan
```
![image](https://github.com/user-attachments/assets/a8de3c9b-4300-454f-b15f-63de4925c28f)  


実行すると、動作が遅いことが分かると思います。速度の改善を目指してみてください。  
次のページに解析方法や改善案を載せているので、見てみてください。  
[次のページ（swan改善案）](https://github.com/takgto/exercise/wiki/swan%E6%94%B9%E5%96%84%E6%A1%88)  
