**1. DPUチューニングの概略**  
　KV260にはDPUCZDX8GというアーキテクチャのDPUが搭載されている。DPUCZDX8Gでは、8種類の規模の違うDPUコア(B512, B800, B1024, B1152, B1600, B2304, B3236, B4096)を1つまたは複数構築することが可能である。授業で使うKV260ではB4096を１つのみ搭載しており、[kv260-benchmark-b4096](https://docs.amd.com/r/ja-JP/pg338-dpu/%E6%A9%9F%E8%83%BD)とういアプリケーションで動作する。kv260はそのリソースの制限からB4096コアを１つのみ組み込むことができる。一方、コアをもっと規模の小さいものにし複数コアで並列化により処理速度を上げるという手も考えられる。例えば、B512x3~4, B1600x2, B1024x3と複数コアにするなど、但し、リソースが足りるかどうかは実際に細かいconfigの設定を調整してみないとわかりません（調整方法については後述する）。また、さらにクロック周波数を高くする方法も考えられる。

**2. DPUチューニングの方法**  
　ここで説明する方法は、VivadoとVitisの両方の開発ツールを使う。vivadoでベースの回路図を作成し、VitisでDPUを組み込み、コアの種類・個数及びRAMなどのリソースの設定を行う。
![画像1](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/b4fe6829-c5bc-42a1-8c9b-6b762ea3d3bd)

　図１にはDPUチューニングを行うための手順を示した。を示した。今回の手順は、Qiitaの記事 "[KV260向けにVitisプラットフォームを作成してDPUを動かす その1 (Vitis 2022.1 + Vitis-AI v2.5)](https://qiita.com/lp6m/items/df1b87b11f8275ee6210)"とほぼ同じである。  
<br/>
**STEP1:** Vivadoを使                                                                                                                                                                                         
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/78ecb81f-fd37-4816-ad83-ea616d5f5a0a)  
<br/>

プロジェクトを作成する。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f28e66d4-16a6-4159-9bb2-6351a62138dc)  
platformを選択する。今回はclockが5系統のkv260_platform_clk5
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/2aaa07d0-c623-4db6-83d2-6b05e5683ed3)  
Project名を入力する。今回はdpuprjとする。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/611920d4-8b78-4687-90b5-c2d27a276b53)  
Sysroot pathに/opt/petalinux/2022.1/sysroots/cortexa72-cortexa53-xilinx-linuxディレクトリを設定する。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f7419852-e12c-4fe5-a789-2eab6966ea33)  
TemplatesからDPU Kernelを選択して、プロジェクトを作成する。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/16a89a82-9cba-4ff5-b240-d8f05089d1da)  
Explorerウインドウのdpu_trd_kernelsからsrc->prj->Vitis->dpu_conf.vhを開いてDPUのコンフィグレーションを変更する。ここではB1024を設定している。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/68adc457-f28e-4f11-8554-d753039e2d4f)  
Explorerからdpuprj_system_hw_link.prjを開いてカーネルの個数の設定を変更します。
今回はsoftmaxコアは不要なのでsfm_xrt_topは削除した。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/f644f4ac-1370-43ed-a862-1256a5c0b9a7)  

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/214927c9-7fc3-4645-9ac6-d47f0fb7074d)

最初はdpu-link.cfgがうまく生成されないためErrorで終わる。viかVS codeを用いてdpuprj_system_hw_link/Hardware/dpu_link.cfgを以下のように編集する。  

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/9d549683-5bb1-4cfd-939c-5c3948706657)  

同じディレクトリでmakeを実行するとコンパイルが始まる。2～3時間でdpu.xclbinというファイルができる。  

**3. KV260へのファイル転送**  
KV260には次の３つのファイルを転送する必要がある。  
① **dpu.bit.bin** : dpu.xclbinの拡張子の名前を変更してできる。  
② **dpu.dtbo** : $HOME/workspace/vivado/kv260_platform_clk5/dtg_output/pl.dtboのplをdpuに変える。  
③ **shell.json** : viかVS codeで{"shell_type" : "XRT_FLAT", "num_slots": "1"}を書き込んだファイルを用意する。  
<br/>
転送先は、KV260の/lib/firmware/xilinx/の下に、dpuという名前のディレクトリを作って、そこに転送する。  

**4. KV260上でのプラットフォームの切り替え**  
xmutil listappsで現在のプラットフォームや使えるプラットフォームをリストアップすることができる（図２）。この場合、Active_slot(右端の列)0がkv260-benchmark-b4096なので、DPU B4096コアが使用される環境となっている。
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/fd569315-d144-4f17-a3f1-1171ec742de1)  
ここで、xmutil unloadappで一旦全てのslotをnon-activeにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e2a4ca66-fceb-4f15-9b38-eda616a926c6)  
次にxmutil loadapp dpu_512x2でdpu_512x2の環境をaciveにする。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/c507abb3-1fb0-4baa-9b5f-82f7046e10f4)  
この状態でdpuがloadされているかを見るにはshow_dpuコマンドを使う。  
```bash
show_dpu
```
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/87591e4f-fe34-4e27-b333-1644cdf7987a)  
確かにDPUが２つloadされているのがわかる。fingerprintはDPUのコアやversionの情報が埋め込まれた識別番号である。さらに詳しい情報を見るにはxdputil queryを使う。 
```bash
xdputil query
``` 
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/249d18f8-9576-4ffc-8458-d42cbbf3c42a)  
Vitis-AIでネットワークモデルを量子化する際に最後にcompileを行うが、この時使うarch.jsonにもfingerprintの情報が含まれている。このarch.jsonのfingerprintとshow_dpuつまりプラットフォームのfingerprintが一致していないとネットワークモデルはこのプラットフォームでは実行できない。よって、プラットフォームを作った時のarch.json ( <vitis project directory>/dpu_512x2_system_hw_link/Hardware/dpu.build/link/vivado/vpl/prj/prj.gen/sources_1/bd/design_1/ip/design_1_DPUCZDX8G_1_0/arch.json )を使ってVitis-AIで量子化モデルを再compileする必要がある。なお、arch.jsonはDPUコアの並列数には依存しない。  
DPUにより変更されたarch.jsonを使いコンパイルされた*.xmodelを使えば、今までどおりVARTを使ったyolov3-tinyは次のコマンドで実行できる。
```bash
./yolov3-tiny dpu_yolov3_tiny-512.xmodel ./video/adas.webm
```