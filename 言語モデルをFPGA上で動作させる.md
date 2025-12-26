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
### 1. swanをgit cloneする。
swanというディレクトリができます。その下にsrcフォルダがあり、swanのソースコードが入っています（上の参考サイトにコードの中身や解説が書かれています。）
```bash
git clone https://github.com/turingmotors/swan.git
``` 
### 2. Vitisの起動  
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
<img width="754" height="449" alt="image" src="https://github.com/user-attachments/assets/16a2505c-1114-4c99-a694-ba2cc466602b" />


次にPL(FPGA)側のソースコードをimportします。まず次の画面の左上の Explorer から swan_kernels/src を右クリックし、Import Sources を選択します。
この時、Active build configuarationをHardwareにします。
<img width="755" height="451" alt="image" src="https://github.com/user-attachments/assets/5293a7ed-6fec-4baa-85aa-3c7483421913" />

次の画面のFrom directoryでBrowseを選択し、git cloneしてできたswanの下のsrcを選択してOpenします。次の画面が現れるはずです。ここで、Kernel_と先頭についてたファイル（計6つ）を選択してFinishをクリックします。Kernel_がつくとFPGA側の高位合成C program(HLSC)であることを意味します。
<img width="715" height="696" alt="image" src="https://github.com/user-attachments/assets/ab7da9ca-afb4-45b7-bcc8-4d9f4c29c4b4" />

ァイルを追加できたら、右上のExplorerから swan_kernels/swan_kernels.prj を選択し、丸いアイコンの Add Hardware Functionsをクリック
<img width="786" height="469" alt="image" src="https://github.com/user-attachments/assets/7e2c4ef0-5db7-4817-b019-d446d9eb7f8a" />

kernel_と先頭についたファイルを選択してOKをクリック
<img width="797" height="838" alt="image" src="https://github.com/user-attachments/assets/14c3a7fd-367c-41df-ba2f-5128d34a6da2" />

次の図はKV260の構成を示したものです。図のPL側とPS側のビルドを次に行います。
<img width="480" height="293" alt="image" src="https://github.com/user-attachments/assets/50d46f9c-8e03-4ded-9168-c140339f329c" />

### 3. PL(FPGA)側Programのビルド
エクスプローラの左側のswan_system_hw_linkを選択して上のメニューの下にある金づちマークをクリックするとビルドが始まります。約50分かかります。  
TargetがHardwareであることを確認すること。ビルドが終了するとHardwareのフォルダができ、そこにbinary_container_1.xclbinが生成されます。
<img width="646" height="463" alt="image" src="https://github.com/user-attachments/assets/d5357667-ecb5-4c64-808e-d34c0e072aca" />

### 4. ホスト側Programのビルド
PL側と同様に、今度はswan/srcを右クリックしてimport sourcesを選択、swan リポジトリのsrcディレクトリにあるホストプログラム（kernel_*以外全て）を追加します。
<img width="621" height="445" alt="image" src="https://github.com/user-attachments/assets/d98c27cf-b229-46d8-a237-be1be6c07391" />

swan.prjを選択して、メニューの金づちマークをクリックします。こちらのビルドは直ぐに終了します。swan/Hardwareの下にswanという実行ファイルができます。
<img width="682" height="458" alt="image" src="https://github.com/user-attachments/assets/15319288-7358-4775-bebb-5720dece783d" />

[注意点]
- 「error while loading shared libraries: libxilinxopencl.so.2: cannot open shared object file: No such file or directory」のようなエラーが出る場合は、KV260 のデフォルトの rootfs に XRT がインストールされていないことが原因です。しかし、`sudo apt install xrt`ではなく以下のコマンドを使用してください。  
--> 次のコマンドを実行するにはKV260とPCをネットワーク共有して、KV260からインターネットサイトが見えるようにしないとなりません。行う前にTAに相談ください。
```bash
$ sudo apt install zocl-202210.2.13.479-r0.0.xilinx_k26_kv
$ sudo apt install xrt-202210.2.13.479-r0.0.cortexa72_cortexa53
$ sudo apt install packagegroup-petalinux-opencv
```
xrtに含まれるzoclのバージョンが新しいと正常に動作しないようです。  

### 5. KV260へのファイル転送
次の３つのファイルはKV260のホームディレクトリ(/home/root)に置きます。自分用のディレクトリを作ってその下に置いても構いません。
WSL2において、
* ~/kv260_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bin にリネームしたもの
* ~/kv260_swan/swan/Hardware/swan
* ~/swan/model (TAから)

/lib/firmware/xilinx/swanディレクトリを作成しそこに置く  
* kv260_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bit.bin にリネームしたもの  
* pl.dtbo (TAから)  
* shell.json (下の内容のテキストファイル. 自分で作成する)  
```bash
{
  "shell_type" : "XRT_FLAT",
  "num_slots": "1"
}
```

### 6. SWANの実行
まず、xmutilコマンドを用いてPLにハードウェアを生成します。
KV260上で、
```bash
sudo xmutil listapps
sudo xmutil unloadapp
sudo xmutil loadapp swan
```
Loaded to Slot 0と出れば成功です。

これで、ホームディレクトリにある swanを実行すると、KV260上でLLMが動き出します。

<img width="1242" height="500" alt="image" src="https://github.com/user-attachments/assets/a6837857-7495-4178-8d31-b7ea3420f86e" />

お世辞にも早いとは言い難いですが、わずか~4GBメモリのFPGAボード上で小型LLMが動きます。

先の参考資料には、PCだけでSWANを実行する方法が載ってます。直ぐにできますのでやってみてください。

### 7. 改良するためには、
主に応答速度を改良するには、次の方法があると思います。

1. HLSプラグマ最適化
#pragma HLS PIPELINE：ループのパイプライン化
#pragma HLS UNROLL：ループ展開で並列度向上
#pragma HLS ARRAY_PARTITION：BRAMの並列アクセス
II（Initiation Interval）の改善

2. カーネル統合 + Dataflow化
現在は各カーネルが完全に終わってから次のカーネルが開始、中間データは毎回DRAMに書き戻しているので効率いいとは言えません。

時間 →

[RMSNorm] ──完了──→ [DRAM書込] → [DRAM読込] → [MatMul] ──完了──→ [DRAM書込] → [DRAM読込] → [Softmax]
                      ↑                           ↑
                      └─── 毎回DRAMを経由 ─────────┘ 
Dataflow化（パイプライン） 
時間 →
 
[RMSNorm] ─────────────────────────→
     ↓ (hls::stream / FIFO)
     └──→ [MatMul] ─────────────────────────→
               ↓ (hls::stream / FIFO)
               └──→ [Softmax] ─────────────────→

※ 各処理が重なって動作（パイプライン）
※ 中間データはFIFO経由（DRAM不要）

3. タイリング + オンチップバッファ
大きな行列を小さなタイル（ブロック）に分割し、タイル単位で処理する。
行列演算を小ブロックに分割し、BRAMにタイルをキャッシュしてDRAMアクセス回数を削減。
これは、
行列B (512×512) 
      ┌───┬───┬───┬───┐
      │B00│B01│B02│B03│
      ├───┼───┼───┼───┤
      │B10│B11│B12│B13│
      ├───┼───┼───┼───┤
      │B20│B21│B22│B23│
      ├───┼───┼───┼───┤
      │B30│B31│B32│B33│
      └───┴───┴───┴───┘
         
行列A (512×512)              結果C (512×512)
┌───┬───┬───┬───┐           ┌───┬───┬───┬───┐
│A00│A01│A02│A03│           │C00│C01│C02│C03│
├───┼───┼───┼───┤           ├───┼───┼───┼───┤
│A10│A11│A12│A13│     →     │C10│C11│C12│C13│
├───┼───┼───┼───┤           ├───┼───┼───┼───┤
│A20│A21│A22│A23│           │C20│C21│C22│C23│
├───┼───┼───┼───┤           ├───┼───┼───┼───┤
│A30│A31│A32│A33│           │C30│C31│C32│C33│
└───┴───┴───┴───┘           └───┴───┴───┴───┘

各タイル: 128×128 = 64KB (これならBRAMに収まる)

4. より小さなモデルへの変更
* TinyLlama、SmolLM等の軽量モデル
* 層数・hidden sizeの削減

5. 量子化
* モデル自体をfloat32からINT8等に量子化
* メモリ転送量が1/4〜1/8に削減
* DSPの利用効率も向上

## どれも難易度は高いです。特に、量子化やネットワークの変更はLLMの重み係数を学習し直しする必要がでてくるかもしれませんので更に難易度は上がります。