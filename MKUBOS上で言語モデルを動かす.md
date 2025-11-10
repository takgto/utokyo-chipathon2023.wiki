LLMをMKUBOS上で動作させます。  

以下のサイトを元にしています。LLMの説明や実装方法等の解説もあるので、参考にしてください。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  

swanは、上記サイトの著者が作成した言語モデル（LLM）です。実行すると、英語で物語を作ってくれます。  
去年の講座では上記サイトと同様にKV260上で動作させましたが、リソースが少なく、改善が難しかったため、リソースの大きいMKUBOSに実装します。  
FPGAに実装して実行すると、PCで行った場合と比べてかなり遅いです。実行すると、最後に動作速度が表示されるので、できるだけ早くなるよう改善してみてください。  

## 0. ファイルを準備する
TAに「MKUBOS上でswanを動かしたい」と伝えてもらえたら、MKUBOSの基板をお渡しします。  
MKUBOSの基板には、既にSDカードイメージが書き込まれているSDカードが入っているので、電源を入れるとそのカードからブートします。  

以下のグーグルドライブに必要なファイルが置いてあります。ダウンロードして使ってください。  
[MKUBOS_swan[(https://drive.google.com/drive/folders/1OPNL9sytIqirgpBulz1wJrSdZ-ruGaMc)  
* カスタムプラットフォーム用パッケージ`mkubos-swan-pkg.tar.gz`
* デバイスツリー`swan.dtbo`

作業はUbuntu(WSL2)で行います。Dockerの起動は不要です。ホームにswan用のディレクトリを作って始めるといいかもしれません。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
mkdir mkubos_swan
cd mkubos_swan
```
等。  

渡したファイルはGUIまたは`cp`コマンドを使ってUbuntuに移動させます。`.tar.gz`ファイルは以下のように`tar`コマンドで解凍します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo tar -zxvf mkubos-swan-pkg.tar.gz
```
解凍すると、software-componentディレクトリが出てきます。ディレクトリの名前をmkubos_custom_pkgにリネームします。  

mkubos_custom_pkgに移動して、権限を付与します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd mkubos_custom_pkg
chmod u+x sdk.sh
```

以下のコマンドを実行して、sysrootディレクトリを生成します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
./sdk.sh -d .
```
途中で「続けますか？」と聞いてくるので`y`と答えてください。  

## 1. swanのクローン
以下のコマンドでswanをクローンします。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd ~/mkubos_swan
git clone git@github.com:turingmotors/swan.git
```

swanディレクトリに移動します。  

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

## 2. swan（LLM）をPCで試す。
まずは、自分のPC上でswanが動作するか確認します。  
WSLのコマンドラインに、以下のコマンドを１行ずつ入力して、makeファイルを作成後、swanを実行してみてください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)  
```bash
mkdir build && cd build
cmake ..
make
cd ..
./build/swan
```

swanのソースコードの内容についてはここでは触れません。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
最初にも示したこのサイトに詳細が書かれているので読んでみてください。  

## 3. プラットフォームプロジェクトを作る
mkubos_custom_pkgディレクトリに移動し、Vitisを起動します。  
KV260のサイトで使っているVitisと、PCに入れているVitisのバージョンが異なるため、`vitis &`で起動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd mkubos_custom_pkg
vitis &
```

- Vitisが開かない時はMobaXtermでVitisのGUIを開く設定ができていない可能性があります。以下の作業を行ってください。  

Mobaxtermで`start local terminal`ボタンをクリック  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/22813874-2a0a-4dfc-afe0-5cdddb732790)
表示されるDISPLAY環境変数を以下のように設定する。  
```bash
export DISPLAY=192.168.2.228:0.0 
```
  
MobaXtermの設定を変更する  
MenuのSettings--> X11のtab--> X11 remote accessをfullにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2bb3f6e-4c44-400a-a24b-a7cd22b85741)

また、MobaXtermを閉じてしまうとVitisのGUIが開かない場合があります。MobaXtermを開いたままコマンドを打ってVitisを使ってください。  

## 4. カスタムプラットフォームを作る
最初に、CPUで動かすホストプログラムとFPGAに生成するカーネルを統括するアプリケーションプロジェクトを作成します。  
アプリケーションプロジェクト用のディレクトリを作成します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)```bash
mkdir mkubos_swan
cd mkubos_swan
```

以下のコマンドを使ってVitisを起動してください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
vitis &
```
ワークスペース ディレクトリとして`mkubos_custom_pkg`ディレクトリを選択します。  

新しいプラットフォーム プロジェクトを作成します。  
[Create platform project]または[File] → [New] → [Platform Project] をクリックし、プラットフォーム プロジェクトを作成します。  
プロジェクト名を入力します。この例の場合、「mkubos_custom」と入力します。[Next] をクリックします。  
[Platform] ページで次を実行します。  
[Browse] ボタンをクリックし、mkubos_cutom_pkgディレクトリにあるsystem_wrapper.xsa を選択します。  
オペレーティング システムを [linux] に設定します。  
プロセッサを [psu_cortexa53] に設定します。  
アーキテクチャを [64-bit] に設定します。  
[Generate boot components]: オフ。ここでは、PetaLinux で生成されたブートコンポーネントを使用します。  
[Finish] をクリックします。  

[mkubos_swan]タブでソフトウェア設定を指定します。    
[linux on psu_cortexa53]を選択し、[Browse] ボタンを使用して次のようにファイルおよびディレクトリを選択します。  
[Bif file]: ドロップダウン アイコンをクリックして、[Generate BIF] を選択します。  
[Boot Components Directory]: mkubos_custom_pkg/pfm/boot を選択し、[OK] をクリックします。  
[FAT32 Partition Directory]: mkubos_custom_pkg/pfm/sd_dir を選択し、[OK] をクリックします。  

[Explorer]タブで mkubos_customと書いてあるところを触り、[Build] ボタン（金槌のボタン）をクリックしてプラットフォームを生成します。  

## 5. swanアプリケーションプロジェクトを作る
いよいよFPGAのプロジェクトを作成します。  
mkubos_swanディレクトリに戻り、アプリケーションプロジェクト用のディレクトリを作ります。同じ名前ですが、mkubos_swanがいいのではないかと思います。他の名前でもいいです。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd ..
mkdir mkubos_swan 
cd mkubos_swan
```

mkubos_swanディレクトリで、Vitisを起動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
vitis -workspace .
```
Vitisが起動したら、まず`Add Custom Platform`を選択します。  
`＋`ボタンを押して、`mkubos_custom_pkg/mkubos_custom`ディレクトリに移動して、`Open`を押します。`OK`を押して閉じます。  

`Create Application Project`を選択します。  
`Next`を押した後、先程追加したプラットフォームの`mkubos_custom`を選択します。  
Application Project Name を swan にします。この時、System project nameは自動的に swan_system になります。  
`Sysroot Path`に配布した`mkubos_custom_pkg/sysroots/cortexa72-cortexa53-xilinx-linux`を選択してください。`Root FS`、`Kernel Image`は空欄で大丈夫です。  
`Empty Application`を選択して`Finish`を押します。  

## 6. ビットストリームをビルドする
左上の Explorer から swan_kernels/src を右クリックし、Import Sources を選択します。すると選択ウィンドウが開くので、Browse… で swan/srcディレクトリを選択し、kernel_*.cppと名前の付くファイルを追加します。  
ファイルを追加できたら、左上のExplorerから swan_kernels/swan_kernels.prj を選択し、丸いアイコンの Add Hardware Functionsを押してkernel_*と名の付く関数を選択します。  
カーネル関数を指定出来たら、左上のExplorerのswan_system_hw_link/swan_system_hw_link.prjをダブルクリックします。swan_system_hw_linkタブが開くので、右上のActive build configurationをHardwareに変更して、金槌のアイコンをクリックしてビットストリームのビルドを開始します。これには数分掛かります。  
ビルドが完了すると、swan_system_hw_link/Hardware 以下に binary_container_1.xclbinが生成されています。これがビットストリームです。  

## 7. ホストプログラムをビルドする
左上のExplorerで、swan/src を右クリックし、Import Sources を選択します。swan/srcディレクトリを選択し、kernel_*i以外の関数を追加します。  
左上のExplorerのswan/swan.prjをダブルクリックした後、金槌アイコンをクリックしてホストプログラムをビルドします。  
ビルドが完了すると、swan/Hardware以下に実行ファイルが生成されます。  

## 8. MKUBOSに各種ファイルを転送する
scpコマンドを用いて、MKUBOSに以下のファイルを転送します。  
* mkubos_swan/swan/Hardware/swan
* mkubos_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bin にリネームしたもの
* swan.dtbo (渡したファイル)
* modelディレクトリ

MKUBOSをシリアルとイーサネットで接続します。  
MobaXtermを起動して、まずシリアルでログインします。  
ログインID：petalinux
パスワード：petalinux

アドレスを指定します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0 up
```

転送には以下のコマンドを使ってください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
scp swan petalinux@192.168.137.67:~
scp binary_container_1.bin petalinux@192.168.137.67:~
scp swan.dtbo petalinux@192.168.137.67:~
scp -r model petalinux@192.168.137.67:~
```

## 9. MKUBOSににswanハードウェアを生成する
以下のコマンドを使ってハードウェアを生成します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
sudo fpgautil -b binary_container_1.bin -o swan.dtbo
```

## 10. swan on FPGAを実行する
以下のコマンドでswanを実行します。  

![serial小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/14abc4b9-0c4a-4e88-8822-065579c94fa0)
```bash
./swan
```