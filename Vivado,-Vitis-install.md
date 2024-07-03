DISPLAYの設定  
Mobaxtermで`start local terminal`ボタンをクリック
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/22813874-2a0a-4dfc-afe0-5cdddb732790)
表示されるDISPLAY環境変数を以下のように設定する。  
```bash
export DISPLAY=192.168.2.228:0.0 
```
  
MobaXtermの設定を変更する  
MenuのSettings--> X11のtab--> X11 remote accessをfullにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2bb3f6e-4c44-400a-a24b-a7cd22b85741)

XilinxのダウンロードページからLinux版インストーラをダウンロードする。  
https://japan.xilinx.com/support/download/index.html/content/xilinx/ja/downloadNav/vivado-design-tools/archive.html  
Vivado アーカイブの2022.1 Linux 自己解凍型インストーラー`Xilinx_Unified_2022.1_0420_0327_Lin64.bin`をダウンロードする。  
インストールディレクトリは次のコマンドで作っておく。  
```bash
sudo mkdir -p /tools/Xilinx  
```
インストールに必要なライブラリのインストール
```bash
sudo apt update  
sudo apt install -y gnome-icon-theme libswt-gtk-4-jni  
```
AMDのダウンロードサイトからLinux用自己解凍型ウェブインストーラーをダウンロードして実行する。
```bash
sudo ./Xilinx_unified_2022.1_0420_0327_Lin64.bin
```

インストール手順の詳細は次の記事を参照する。  
https://qiita.com/basaro_k/items/04eea702c83a927f920c  

GUIのウィンドウが出てきたら、Nextをクリックする。
Xilinxに登録したE-mailとPasswordを入力する。  
E-mail：nitami@g.ecc.u-tokyo.ac.jp  
Password：U%WR2ktEw+B9jk2  
Nextをクリック。  

必要なツールを選択してNextをクリック。  
<img width="407" alt="image" src="https://github.com/takgto/utokyo-chipathon2023/assets/133295016/1d308ad1-f75e-44f8-a6e0-f226eb1d39a4">  

I Agreeのチェックを全て入れてNextをクリック。  
最後にinstallをクリック。

自動インストーラーでインストール後

```bash
sudo apt update
sudo apt install libtinfo-dev
sudo ln -s /lib/x86_64-linux-gnu/libtinfo.so.6 /lib/x86_64-linux-gnu/libtinfo.so.5
```
次のファイル
$HOME/.bashrc  
の一番下に次を追加する。  

```bash
source /tools/Xilinx/Vivado/2022.1/settings64.sh  
source /tools/Xilinx/Vitis/2022.1/settings64.sh  
source $HOME/petalinux/2022.1/settings.sh  
```
その後、

```bash
source .bashrc
```
を実行して、  

```bash
vivado&
```  
で立ち上がるはず。  

**petalinuxのインストール**  
Xilinxのダウンロードサイトからインストーラーをダウンロードする。  
_petalinux-v2022.1-04191534-installer.run_  
次のコマンドでパッケージをインストールする。

```bash
sudo dpkg --add-architecture i386  
sudo apt update  
sudo apt install -y iproute2 gcc g++ net-tools libncurses5-dev zlib1g:i386 libssl-dev flex bison libselinux1 xterm autoconf libtool texinfo zlib1g-dev gcc-multilib build-essential screen pax gawk python3 python3-pexpect python3-pip python3-git python3-jinja2 xz-utils debianutils iputils-ping libegl1-mesa libsdl1.2-dev pylint cpio
```
```bash
which pylint
cd <pylint directory>
ln -s pylint pylint3
```

```bash
mkdir -p $HOME/petalinux/2022.1  
```
インストーラーをダウンロードしたディレクトリで以下を実行すればインストールされるはず。  

```bash
./petalinux-v2022.1-04191534-installer.run --dir $HOME/petalinux/2022.1  
```
**kv260 Vivado,Vitis platformのコピー**  
USBメモリからsysroots2022.1.tar.gzをwindows explorerを使ってUbuntuの$HOME以下のディレクトリにコピーする。例えば、$HOME/downloadsディレクトリにダウンロードしておくとする。  
次のコマンドで/opt/petalinux/2022.1にcopyする。

```bash
sudo cp $HOME/downloads/sysroots2022.1.tar.gz /opt/petalinux/2022.1/
sudo tar -xvzfh sysroots2022.1.tar.gz
```
**platformのコピー**
USBメモリからplatformsをwindows explorerを使ってUbuntuの$HOME以下のディレクトリにコピーする。例えば、$HOME/downloadsディレクトリにダウンロードしておくとする。
次のコマンドでVivado, Vitisのインストールディレクトリにコピーする。
<br/>
```bash
sudo mv $HOME/downloads/platforms/vivado/kv260_* /tools/Xilinx/Vivado/2022.1/platforms
sudo mv $HOME/downloads/platforms/vitis/kv260_* /tools/Xilinx/Vitis/2022.1/platforms
```
**DPUCZDX8Gのコピー**
USBメモリからDPUCZDX8G.tar.gzを$HOMEにコピーする（Vitis-AI reference designからもダウンロードできる）。その後、次のコマンドで解凍する。
```bash
tar -xvzf DPUCZDX8G.tar.gz
```
**Vitisのアンインストール方法**
```bash
sudo /tools/Xilinx/.xinstall/Vitis_2022.1/xsetup -Uninstall
```
**xsctの修正**
which xsctでdirectoryを調べて、そのディレクトリ（通常は、/tools/Xilinx/Vitis/2022.1/bin/に移る。  
sudo vi xsctで238行を以下のように修正（コメントアウト）する。  
```bash
# Use rlwrap to invoke XSCT

[#if](javascript:void(0);) [[ "$interactive_mode" = "0" && "$use_rlwrap" = "0" ]]; then

  "$RDI_BINROOT"/loader -exec rdi_xsct "${RDI_ARGS[@]}"

[#else](javascript:void(0);)

#  "$RDI_BINROOT"/unwrapped/"$RDI_PLATFORM$RDI_OPT_EXT"/rlwrap -rc -b "(){}[],+= & ^%$#@"";|\\" -f "$HDI_APPROOT"/scripts/xsct/xsdb/cmdlist -H "$LOG_FILE" "$RDI_BINROOT"/loader -exec rdi_xsct "${RDI_ARGS[@]}"

[#fi](javascript:void(0);)
```
