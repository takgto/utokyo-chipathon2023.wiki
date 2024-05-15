DISPLAYの設定  
Mobaxtermでstart localをクリック
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/22813874-2a0a-4dfc-afe0-5cdddb732790)
表示されるDISPLAY環境変数を以下のように設定する。
export DISPLAY=192.168.2.228:0.0 
<br/>
MobaXtermは次の設定変更が必要  
MenuのSettings--> X11のtab--> X11 remote accessをfullにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2bb3f6e-4c44-400a-a24b-a7cd22b85741)
<br/>
下記ページを参照、間違ってwindows版をダウンロードしないこと、自己解凍型インストーラーXilinx_Unified_2022.1_0420_0327_Lin64.binをダウンロードする。  
インストールディレクトリは次のコマンドで作っておく。  
```bash
sudo mkdir -p /tools/Xilinx  
```
インストール手順は次の記事を参照する。  
https://qiita.com/basaro_k/items/04eea702c83a927f920c  
<br/>

自動インストーラーでインストール後

```bash
sudo apt update
sudo apt install libtinfo-dev
sudo ln -s /lib/x86_64-linux-gnu/libtinfo.so.6 /lib/x86_64-linux-gnu/libtinfo.so.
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
sudo apt install -y iproute2 gcc g++ net-tools libncurses5-dev zlib1g:i386 libssl-dev flex bison libselinux1 xterm autoconf libtool texinfo zlib1g-dev gcc-multilib build-essential screen pax gawk python3 python3-pexpect python3-pip python3-git python3-jinja2 xz-utils debianutils iputils-ping libegl1-mesa libsdl1.2-dev pylint3 cpio
```

```bash
mkdir $HOME/petalinux/2022.1  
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

**プロジェクトの作成**  
レポジトリを追加する。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/78ecb81f-fd37-4816-ad83-ea616d5f5a0a)
プロジェクトを作成する。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f28e66d4-16a6-4159-9bb2-6351a62138dc)

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/2aaa07d0-c623-4db6-83d2-6b05e5683ed3)

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/611920d4-8b78-4687-90b5-c2d27a276b53)

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f7419852-e12c-4fe5-a789-2eab6966ea33)

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/16a89a82-9cba-4ff5-b240-d8f05089d1da)






