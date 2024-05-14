DISPLAYの設定  
Mobaxtermでstart localをクリック
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/22813874-2a0a-4dfc-afe0-5cdddb732790)
表示されるDISPLAY環境変数を以下のように設定する。
export DISPLAY=192.168.2.228:0.0 

MobaXtermは次の設定変更が必要  
MenuのSettings--> X11のtab--> X11 remote accessをfullにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2bb3f6e-4c44-400a-a24b-a7cd22b85741)

下記ページを参照、間違ってwindows版をダウンロードしないこと、自己解凍型インストーラーXilinx_Unified_2022.1_0420_0327_Lin64.binをダウンロードする。  
インストールディレクトリは次のコマンドで作っておく。  
sudo mkdir -p /tools/Xilinx  

インストール手順は次の記事を参照する。  
https://qiita.com/basaro_k/items/04eea702c83a927f920c  

自動インストーラーでインストール後  
sudo apt update  
sudo apt install libtinfo-dev  
sudo ln -s /lib/x86_64-linux-gnu/libtinfo.so.6 /lib/x86_64-linux-gnu/libtinfo.so.5 

次のファイル
$HOME/.bashrc  
の一番下に次を追加する。  
source /tools/Xilinx/Vivado/2022.1/settings64.sh  
source /tools/Xilinx/Vitis/2022.1/settings64.sh  
source /tools/Xilinx/petalinux/2022.1/settings.sh  
その後、  
source .bashrc  
を実行して、  

vivado&  
で立ち上がるはず。  
  
petalinuxのインストール  
同じインストーラーを立ち上げてpetalinuxを選択する。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c6903e10-4328-4772-afb3-700d5811ef44)  

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/0632535a-677e-467c-82fc-4a20326ffbaa)

