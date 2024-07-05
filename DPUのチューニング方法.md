**1. DPUチューニングの概略**  
　KV260にはDPUCZDX8GというアーキテクチャのDPUが搭載されている。DPUCZDX8Gでは、8種類の規模の違うDPUコア(B512, B800, B1024, B1152, B1600, B2304, B3236, B4096)を1つまたは複数構築することが可能である。授業で使うKV260ではB4096を１つのみ搭載しており、[kv260-benchmark-b4096](https://docs.amd.com/r/ja-JP/pg338-dpu/%E6%A9%9F%E8%83%BD)とういアプリケーションで動作する。kv260はそのリソースの制限からB4096コアを１つのみ組み込むことができる。一方、コアをもっと規模の小さいものにし複数コアで並列化により処理速度を上げるという手も考えられる。例えば、B512x3~4, B1600x2, B1024x3と複数コアにするなど、但し、リソースが足りるかどうかは実際に細かいconfigの設定を調整してみないとわかりません（調整方法については後述する）。また、さらにクロック周波数を高くする方法も考えられる。

**2. DPUチューニングの方法**  
　ここで説明する方法は、VivadoとVitisの両方の開発ツールを使う。vivadoでベースの回路図を作成し、VitisでDPUを組み込み、コアの種類・個数及びRAMなどのリソースの設定を行う。
![画像1](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/b4fe6829-c5bc-42a1-8c9b-6b762ea3d3bd)

　図１にはDPUチューニングを行うための手順を示した。を示した。今回の手順は、Qiitaの記事 "[KV260向けにVitisプラットフォームを作成してDPUを動かす その1 (Vitis 2022.1 + Vitis-AI v2.5)](https://qiita.com/lp6m/items/df1b87b11f8275ee6210)"とほぼ同じである。  
<br/>
**STEP1:** Vivadoを使って基本となる回路を作成する（DPUは除く）。基本要素は、Zynq UltraScale+ MSoC、clock, reset, interrupt controllerである。Qiita記事では、クロックを100MHz, 150MHz, 200MHz, 300MHz, 400MHzと５系統のものとしてある。作成は前述のQiita記事を参考にすれば問題なくできるが、Qiita記事と同様にして作成したハードウエアプラットフォームをWSL2の/tools/Xilinx/Vivado/2022.1/platforms/kv260_platform_clk5.xsaに保存してある（200MHz, 400MHzの2系統のものはkv260_platform_clk2.xsaである）。DPUのクロック周波数はこの５系統以外のものにするにはVivado上で設定を変更する必要がある。詳しくはTAに聞いてください。  
<br/>
**STEP2:** Vitisのプラットフォームを作成する。ここで、図とQiita記事ではPetalinuxを作成しているが、授業で使うkv260のpetalinux（SDカード内に入っている）をそのまま使う。sysrootのみsdk.shを使用して作成する（/opt/petalinux/2022.1/sysrootsに作成済み）。

downloadもしくはUSBメモリからのxilinx-zynqmp-common-v2022.1_04191534.tar.gzを$HOME/workspaceの下で展開し、以下を実行  
```bash
cd $HOME/workspace  
./xilinx-zynqmp-common-v2022.1/sdk.sh
```
途中install先を  
"/opt/petalinux/2022.1" Proceed [Yn]?  
と聞かれるが、Yで進める。  
<br/>
次にVitisのプラットフォーム(*.xpfm)を先に作ったVivadoのプラットフォームとsysrootを使って作成する。Vitisのプラットフォームは、/tools/Xilinx/Vitis/2022.1/platforms/kv260_platform_clk5.xpfm, kv260_platform_clk2.xpfmとして用意してあるのでクロック周波数の変更や回路変更以外はこのプラットフォームを使うことができる。  
<br/>
**STEP3:** STEP2で作成したVitisプラットフォームを元にVitisアプリケーション（DPUを加える）を作成する。ここもQiitaの記事どおりに問題なく作成できる。DPUのカスタマイズに関係するのは次の２つのconfig fileである。ここで、Vitisアプリケーションのプロジェクト名をdpuprjとする。  
**dpu-link.cfg:** クロック周波数やDPUの個数などを定義する。<vitis project directory>　/dpuprj_system_hw_link/Hardwareの下にある。  
**dpu_conf.vh:** DPUの種類の指定（B3136, B1600, …など）とRAMの指定と有効か無効か、活性化関数の設定など。詳細は、AMD Document( https://docs.amd.com/r/ja-JP/pg338-dpu/DPU-%E3%81%AE%E8%A8%AD%E5%AE%9A )を参照のこと。  
<br/>
STEP3までエラー無しで終了すると、<vitis project directory>/dpuprj_system_hw_link/Hardwareの下にdpu.xclbinができ、これがKV260で使用するファイルとなる。他にxsctとdtcコマンドで作られるオーバレイ用pl.dtboファイル（詳細は記事参照、これも　に作成済）、shell.json: {"shell_type" : "XRT_FLAT", "num_slots": "1"}が書かれたファイルの３つのファイルが必要である。これをKV260の次のディレクトリに転送する。  
**/lib/firmware/xilinx/(platformのディレクトリ名称)**  
ここで、仮にplatformのディレクトリ名称をdpu_512x2としたならば、先の２つのファイルは次のように名前を変更する必要がある。shell.jsonはそのままでよい。  
**dpu.xclbin → dpu_512x2.bit.bin**  
**pl.dtbo  → dpu_512x2.dtbo**  
転送先（kv260)でのプラットフォーム変更手順は4.で述べる。以上が大まかな流れである。

**5. Vitisアプリケーションプロジェクトの作り方**  
　Qiita記事の”VitisでDPUを搭載したデザインの作成”と同じ手順で進める。ここで、DPUCZDX8G.tar.gzは$HOME/workspace/DPUCZDX8G以下に展開ずみである。

**プロジェクトの作成**  
ここでは、dpuprjというプロジェクト名にした。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/4c9e6465-79a6-4988-8465-90a4f04b7858)  

DPUCZDX8Gのライブラリレポジトリを追加する。  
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

最初はdpu-link.cfgがうまく生成されないためErrorで終わる。ターミナルで  
$HOME/workspace/  

![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/9d549683-5bb1-4cfd-939c-5c3948706657)




