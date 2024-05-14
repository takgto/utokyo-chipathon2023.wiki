DISPLAYの設定  
Mobaxtermでstart localをクリック
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/22813874-2a0a-4dfc-afe0-5cdddb732790)
表示されるDISPLAY環境変数を以下のように設定する。
export DISPLAY=192.168.2.228:0.0 

MobaXtermは次の設定変更が必要  
MenuのSettings--> X11のtab--> X11 remote accessをfullにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2bb3f6e-4c44-400a-a24b-a7cd22b85741)

下記ページを参照  
https://qiita.com/basaro_k/items/04eea702c83a927f920c  

自動インストーラーでインストール後  
sudo apt update  
sudo apt install libtinfo-dev  
sudo ln -s /lib/x86_64-linux-gnu/libtinfo.so.6 /lib/x86_64-linux-gnu/libtinfo.so.5  