このページではswanという言語モデルをVitisとVivadoを使ってKV260に実装する方法を説明します。

[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
このサイトのやり方で、KV260上で言語モデルを動作させます。授業用PCの全てにVitis 2022.1がインストールされています。  
TAに「KV260上でswanを動かしたい」と伝えてもらえたら、次のファイルをUSBからPCのDownloadフォルダにコピーします。
- `kv260_custom_pkg`ディレクトリ（`kv260_custom`と`sysroots`が入っています）  
- `pl.dtbo`（デバイスツリー）
次に、これらフォルダとファイルをWSL側にコピーする。
WSLのターミナルから
```bash
cp kv260_custom_pkg /mnt/c/Users/x-nics-kuroda
cp pl.dtbo /mnt/c/Users/x-nics-kuroda
```

以下、次の手順で言語モデルを作成してください。  
1. swanをgit cloneする。swanというディレクトリができます。その下にsrcフォルダがあり、swanのソースコードが入っています（上の参考サイトにコードの中身や解説が書かれています。）
```bash
git clone https://github.com/turingmotors/swan.git
``` 
2. Vitisの起動  
```bash
mkdir kv260_swan
cd kv260_swan
vitis&
``` 
Vitis IDE Launcherが立ち上がるので、Worksapceの最後がkv260_swanであることを確認して右下のLaunchをクリックする。  
<img width="673" height="378" alt="image" src="https://github.com/user-attachments/assets/2982f8aa-392f-4e4d-b9dc-26c8e3f5dbc6" />

次の画面でCreate Application Projectをクリックする。
<img width="713" height="432" alt="image" src="https://github.com/user-attachments/assets/ee29fb86-d42b-41e2-9840-4364d08ea319" />


次の画面ではそのままNextをクリックする。
<img width="970" height="793" alt="image" src="https://github.com/user-attachments/assets/57674eee-9185-46e1-9cee-2983e9630ead" />

次の画面ではVitis Application Platformを選択する。図の番号の準に渡したkv260_custom_pkgの中のkv260_cutomディレクトリを指定してOpenをクリック。  
<img width="708" height="420" alt="image" src="https://github.com/user-attachments/assets/fcacbe70-34a5-49cd-8474-fadaec3bea8f" />

kv260が新たなプラットフォームとして加わったことを確認してNextをクリック。
<img width="568" height="466" alt="image" src="https://github.com/user-attachments/assets/6e2230b6-15d1-4159-bdb3-21bdfedada70" />

次の画面ではApplication project nameにswanとだけ記入してNextをクリック。
<img width="565" height="466" alt="image" src="https://github.com/user-attachments/assets/f69713ff-7a54-42c9-85b1-784c6fcd124c" />

次の画面では、番号に従ってsysrootの下のcortexa72-cortexa53-xilinx-linuxディレクトリを入力してください。Root FS: と Kernel Imageは空欄のままで構いません。
<img width="801" height="475" alt="image" src="https://github.com/user-attachments/assets/692ff0a6-8d5a-4219-85d5-3ab9331f1431" />

次の画面ではEmpty Applicationを選択して（defaultでEmpty Applicaitonです）、Finishをクリック。
<img width="554" height="453" alt="image" src="https://github.com/user-attachments/assets/f6d99ffc-2071-403d-bf89-f6e4047b54ad" />

次の画面に切り替わるはずです。
<img width="1280" height="757" alt="image" src="https://github.com/user-attachments/assets/2df5bbbe-7181-4cee-bf58-bc0835fa08d9" />

次にPL(FPGA)側のソースコードをimportします。まず次の画面の左上の Explorer から swan_kernels/src を右クリックし、Import Sources を選択します。
この時、Active build configuarationをHardwareにします。
<img width="755" height="451" alt="image" src="https://github.com/user-attachments/assets/5293a7ed-6fec-4baa-85aa-3c7483421913" />

次の画面のFrom directoryでBrowseを選択し、git cloneしてできたswanの下のsrcを選択してOpenします。次の画面が現れるはずです。ここで、Kernel_と先頭についてたファイルを選択してFinishをクリックします。Kernel_がつくとFPGA側の高位合成C program(HLSC)であることを意味します。
<img width="715" height="696" alt="image" src="https://github.com/user-attachments/assets/ab7da9ca-afb4-45b7-bcc8-4d9f4c29c4b4" />











[swanアプリケーションプロジェクトを作る]の章で、Vitis起動後、チュートリアルで作成した`kv260_custom`ディレクトリを指定するところで`kv260_custom_pkg/kv260_custom`を指定します。その次の次のウインドウで`Sysroot Path`を指定するところで`kv260_custom_pkg/sysroots/cortexa72-cortexa53-xilinx-linux`を指定します。`rootfs.ext4`と`Image`は空欄で大丈夫です。  
`pl.dtbo`は最後にKV260の`/lib/firmware/xilinx/swan`に置くファイルです。  
（Xilinxチュートリアルをやってもいいです。SDカードのデータを書き換えればできます。このページの下の方に注意点等が書いてあるので参考にしてください）  

基本的には上記サイトの通りに進めれば実装できますが、そのままやるとエラーになるところがあります。  
以下に回避策を記載しておきますので、確認しつつ進めてください。  

swanはKV260で動作しますが、とても遅いです。改善して早くしたいのですが、KV260に実装されているFPGAは容量が少なくできることが限られています。そのため、より大きいFPGAが実装されているMKUBOSという基板を使ってswanを動かすこともできるようにしました。興味があればTAに声をかけてください。ちなみにMKUBOSでswanを動かしたり改善したりするのは結構時間が掛かります。



### 流れ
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

- Vitisのプロジェクトを作る時、サイトではDomainの画面でSysroot Path, Root FS, Kernel Imageを指定しています。ここはSysroot Pathに配布した`kv260_custom_pkg/sysroots/cortexa72-cortexa53-xilinx-linux`を選択してください。Root FS, Kernel Imageは空欄で大丈夫です。  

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
・pl.dtbo (渡したファイル)  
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