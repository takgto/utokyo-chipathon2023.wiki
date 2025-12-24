このページではswanという言語モデルをVitisとVivadoを使ってKV260に実装する方法を説明します。

[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
このサイトのやり方で、KV260上で言語モデルを動作させます。授業用PCの全てにVitis 2022.1がインストールされています。  

プラットフォームとsysrootsが以下のドライブにあります。ダウンロードして使ってください。  
[KV260_swan](https://drive.google.com/drive/folders/1lS4cJtz-gYzL9CIdsF9pntPcUTuAo1Ev?usp=drive_link)  
kv260_customディレクトリの代わりに渡したプラットフォームのディレクトリを指定してください。  
（Xilinxチュートリアルをやってもいいです。SDカードのデータを書き換えればできます。このページの下の方に注意点等が書いてあるので参考にしてください）  
基本的には上記サイトの通りに進めれば実装できますが、そのままやるとエラーになるところがあります。
以下に回避策を記載しておきますので、確認しつつ進めてください。  

swanはKV260で動作しますが、とても遅いです。改善して早くしたいのですが、KV260に実装されているFPGAは容量が少なく改善が難しいです。そのため、より大きいFPGAが実装されているMKUBOSという基板を使ってswanを動かすこともできるようにしました。KV260上でswanを動かすことができて、興味がある場合はTAに声をかけてください。  

### 全体の流れ
上記サイトとこのページを見比べてやってみてください。  
まずはswanをPC上で動作確認します。  
その後、サイトでは「KV260の開発環境を整える」という章になっていますが、Xilinxのプラットフォームは授業用KV260のものを用意してあるのでそれを用います。Xilinxチュートリアルはやらなくて大丈夫です。  
「swanアプリケーションプロジェクトを作る」という章から始めます。  

### 全体を通して
- 渡したプラットフォームとsysrootsはGUIまたは`cp`コマンドを使ってUbuntuに移動させます。`.tar.gz`ファイルは以下のように`tar`コマンドで解凍します。  
```bash
sudo tar -zxvf sysroots.tar.gz
```
`kv260_custom_platform.zip`は以下のコマンドで解凍してください。  
```bash
unzip kv260_custom_platform.zip
```

- インストールしてあるVitisとVivadoは2022.1です。サイトのやり方ではvitisコマンドに-classicオプションをつけていますが、不要です。    

- 作業はUbuntuで行います。Dockerの起動は不要です。ホームにswan用のディレクトリを作って始めるといいかもしれません。
```bash
mkdir kv260_swan
```
等。  


### swanのPCでの動作確認
- FPGAによるLLM推論：Swanの章でswanのREADMEにあるコマンドがサイトには記載されていません。  
swanをクローン（`git clone git@github.com:turingmotors/swan.git`がうまくいかない時は`git clone https://github.com/turingmotors/swan.git`を試してみてください）してswanディレクトリに移動（`cd swan`）後、以下のコマンドを使用して`model`ディレクトリを作ってください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
mkdir model
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin
```

### swanアプリケーションプロジェクトのビルドについて
- Vitisのバージョンは2022.1なのでclassicのオプションは不要です。Vitisを起動するコマンドは以下です。  
```bash
vitis –workspace .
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

- Vitisのプロジェクトを作る時、サイトではDomainの画面でSysroot Path, Root FS, Kernel Imageを指定しています。ここはSysroot Pathに配布したsysroots/cortexa72-cortexa53-xilinx-linuxを選択してください。Root FS, Kernel Imageは空欄で大丈夫です。  

- 「ビットストリームをビルドする」の「選択する」とは、ダブルクリックのことです。  
例えば「swan_kernels/swan_kernels.prjを選択し、」とは、以下の画像の赤枠のところをダブルクリックします。
![senntakusuru](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c05b6e55-0629-4c4f-bfc1-38a2df4db93f)

- 「error while loading shared libraries: libxilinxopencl.so.2: cannot open shared object file: No such file or directory」のようなエラーが出る場合は、KV260 のデフォルトの rootfs に XRT がインストールされていないことが原因です。しかし、`sudo apt install xrt`ではなく以下のコマンドを使用してください。  
```bash
$ sudo apt install zocl-202210.2.13.479-r0.0.xilinx_k26_kv
$ sudo apt install xrt-202210.2.13.479-r0.0.cortexa72_cortexa53
$ sudo apt install packagegroup-petalinux-opencv
```
xrtに含まれるzoclのバージョンが新しいと正常に動作しないようです。  

- 「V260にswanハードウェアを生成する」で「swanディレクトリを作成し、そこにビットストリーム、pl.dtbo、shell.jsonをコピーします。」と書いてありますが、ホームディレクトリに置くファイルとswanディレクトリに置くファイルが違います。以下のように置いてください。  

　ホームディレクトリに置く  
・kv260_swan/swan/Hardware/swan  
・kv260_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bin にリネームしたもの  
・swan/model (ディレクトリ)  

　/lib/firmware/xilinx/swanディレクトリを作成しそこに置く  
・kv260_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bit.bin にリネームしたもの  
・Kv260_custom/pl.dtbo (チュートリアルにて生成)  
・shell.json (下の内容のテキストファイル)  
```bash
{
  "shell_type" : "XRT_FLAT",
  "num_slots": "1"
}
```

### Xilinxチュートリアル（やる必要はありませんが、やりたくなった時のためのメモです）
- Xilinxチュートリアルは2021.1を参照しているので、2022.1に読み替えてください。BSP等は2022.1を使用し、それに伴いコマンドのパス等を変更してください。  

- プラットフォームが違うとSDカードの書き込みデータを変える必要があります。TAが渡しますので声をかけてください。  

- Vivado、Vitis、PetaLinuxはインストール済です。  
Vitisのインストールディレクトリ
```bash
/tools/Xilinx/2022.1/Vitis
```
```bash
/tools/Xilinx/2022.1/Vivado
```
```bash
~/petalinux
```
また、settingsはWSL2起動時に流してあるので、チュートリアル等で出てくる以下のコマンドは不要です。（流してもいいです）  
```bash
source<Vitis_Install_Directory>/settings64.sh
source<petaLinux_tool_install_dir>/settings.sh
source /tools/Xilinx/Vitis/2023.2/settings64.sh
```

- Xilinxチュートリアルは「vaddを実行する所まで」となっています。これは手順３までやります。その後のswanアプリケーションプロジェクトを作るところで手順４がヒントになります。

**Xilinxチュートリアルでの注意点等**
- 手順１でproc_sys_resetの[ext_reset_in]の画面を開いたとき、バージョンが違うため[Board Part Interface]がないです。代わりに[Select Reset Source]を[/zynq_ultra_ps_e_0]に設定します。

- 手順２でStarter Kit SOM BSPをダウンロード時、Xilinxのサインインを求められます。以下のアカウント情報を使ってください。  

- 手順２でDTG のインストールのチェックアウトでバージョン2022.1 を使ってください。以下のコマンドを使ってください。  
```bash
git checkout xlnx_rel_v2022.1
```

- 手順２でxsctシェルを開いた後、Xilinxチュートリアルでは「hsi open_hw_design」となっているのですが、「hsi::open_hw_design」と入力してください。以降、hsiコマンドはスペースではなく::を入力します。gen_dt.tclにhsiコマンドを保存して、xsct gen_dt.tclコマンドを使用するのもいいでしょう。これを行うと、<desired_dts_filename>で指定したディレクトリにpl.dtsiができます。tclを流さない時はexitで抜けてください。Ubuntuコンソールにcd <desired_dts_filename> 入力でディレクトリ移動してdtc -@ -O dtb -o pl.dtbo pl. dtsiを実行してください。