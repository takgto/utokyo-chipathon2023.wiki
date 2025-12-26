swanを修正してみましょう。解析方法や改善方法の案を以下に示します。  
こちらで用意した改善方法を以下に示しています。もっといい方法を思いついたら試してみてください。  

このページではswanのソースコードの記述を変更する操作が出てきます。ファイルを直接開いてVSCode等で編集しても、Vitisで開いて修正してもいいです。  
注意点があって、アプリケーションプロジェクトをビルドした時にビルドされるソースコードは元のGITでクローンした`swan`のソースコードではなくて、プロジェクトディレクトリにコピーされたファイルです。ファイルを直接開いてVSCode等で編集したい時はプロジェクトディレクトリの中のソースコードを編集してください。カーネルのソースコードの場合は`~/mkubos_swan/mkubos_swan/swan_kernels/src`ディレクトリ、ホストのソースコードの場合は`~/mkubos_swan/mkubos_swan/swan/src`ディレクトリのファイルを編集してください。  
Vitisのエディタで編集する場合は、Vitisの画面の左上の`Explorer`で編集したいソースコードをダブルクリックするとファイルが開けます。  
個人的にはVSCodeの方が文字の色が変わって見やすかったり、コピーアンドペーストがやりやすかったりしますが、Vitisのエディタを使うとそこだけで完結できるので好みで使ってください。  

## 0. 実行時間測定方法について
公開されているSwanのホストコードでは、実行時間の計測にclock()関数を使用していますが、clock()関数の場合、Kenelが実行している時間を正しく計測できていないです。  
そこで、実行時間測定の精度をあげるため、std::chrono::high_resolution_clock 関数を使用して実行時間を測定するよう変更してください。  

`main.cpp`のファイルの１番上に以下の行を追加します。  
```bash
#include <chrono>
```
330行目付近の以下の行を修正します。  
```bash
 clock_t start_clk = clock();
```
コメントアウトか削除して、以下の行を追加します。  
```bash
  auto start_time = std::chrono::high_resolution_clock::now();
```

ちなみに、コメントアウトは、文頭に`//`をつけるか、`/*`と`*/`で文字を挟めばできます。  

387行目付近の以下の行を修正します。  
```bash
  // 7. Print the time and speed.
  clock_t end_clk = clock();
  double decode_time = (double)(end_clk - start_clk) / CLOCKS_PER_SEC;
  std::cout << "Time : " << decode_time << "[s]" << std::endl
            << "Speed: " << args.max_seq / decode_time << "[tok/s]"
            << std::endl;
```
記述の場所も`// 8. Flush OpenCL Device Memory`の前に書かれているので、400行目より下、`#endif // USE_CPU_ONLY`の次の行以降、`return 0;`の前に以下の記述を追加します。  
```bash
  // 7. Print the time and speed.
  auto end_time = std::chrono::high_resolution_clock::now();
  double decode_time = std::chrono::duration<double, std::milli>(end_time - start_time).count();

  std::cout << "Total : " << decode_time / 1000.0 << "[s]" << std::endl
            << "Speed: " << args.max_seq / (decode_time/1000.0) << "[tok/s]"
            << std::endl;
```

## 1. Profiling
まず、各マクロを実行する時にどのくらいの時間が掛かっているのかを調べてみましょう。  
MKUBOSのswanを実行する場所`~`に、`xrt.ini`というファイルを新規作成します。  
`xrt.ini`の内容は以下のようにしてください。  
```bash
[Debug]
profile=true
timeline_trace=true
data_transfer_trace=fine
opencl_trace=true
stall_trace=all
```

VSCodeでMKUBOSに接続できないので、自分のPCで作ってから以下のコマンドでMKUBOSに送ってください。  
```bash
scp xrt.ini petalinux@192.168.1.101:~
```

swanを実行すると、Profile機能をONにしてswanが実行されます。  
Profile機能がONになっていると、実行時間が長くなる傾向があります。  
`xrt.run_summary`と`summary.csv`と`opencl_trace.csv`というファイルがMKUBOSのswanの実行場所にできます。  

できた３つのファイルを自PCに移動します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
scp petalinux@192.168.1.101:~/xrt.run_summary .
scp petalinux@192.168.1.101:~/summary.csv .
scp petalinux@192.168.1.101:~/opencl_trace.csv .
```

`xrt.run_summar`と`summary.csv`を置いた場所で以下のコマンドを実行します。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
vitis_analyzer xrt.run_summary &
```

Summaryを確認しましょう。  
![image](https://github.com/user-attachments/assets/e9380fed-170f-4c03-a16c-0864aab48bb2)  


Timeline Traceを確認しましょう。
![image](https://github.com/user-attachments/assets/4c73e165-cd77-4b9e-bdbc-81cb6109167a)  


![image](https://github.com/user-attachments/assets/a995a993-0b78-485c-8bff-ee8d068aacb4)  
上の図の赤枠のアイコンで見たい波形を見ることができます。  
例えば、虫眼鏡に＋のアイコンを何回かクリックすると以下のように波形が拡大表示されます。拡大されるときの中心はマーカー（上の図の赤い矢印）です。マーカーはドラッグして動かせます。  
![image](https://github.com/user-attachments/assets/c3f91d62-d8f2-4205-9026-aed9a85a49d2)  

## 2. 並列化
ProfileのSummaryを確認すると、matmul (行列・ベクトル乗算)に最も時間がかかっていることがわかります。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)にあるswanのブロック図を以下に示します。  
![ブロック図](https://github.com/user-attachments/assets/96c51366-2590-458f-b011-4af7dd41edec)  
これを見ると、以下の２か所が並列化できそうです。  
1. QKV Attention機構のmatmul計算部分  
2. SwiGLUの前段のmatmul計算部分  

1の計算部分を並列化するやり方を以下に示します。  
2の方をやってみたい場合は、1の並列化を参考に考えてみてください。  

### 2.1 ハードウェアファンクションの複製 
FPGAに実装されているmatmulファンクションを３つに増やします。  
Vitisのswan_system_hw_linkタブを開き、kernel_matmulのCompute Unitsの数を3にします。  
![画像](https://github.com/user-attachments/assets/c7b7b4a6-ca1a-4178-9b8f-cb9dfc33e465)  

また、PS DDR4メモリのアクセスを分散させるために、`connectivity.cfg`ファイルをコンパイルオプションに追加する必要があります。  
`connectivity.cfg`というファイル名のファイルを新規作成し、内容は以下のようにしてください。  
```bash
[connectivity]
sp=kernel_matmul_1.i_vec:HP0
sp=kernel_matmul_1.i_mat:HP0
sp=kernel_matmul_1.o_vec:HP0

sp=kernel_matmul_2.i_vec:HP1
sp=kernel_matmul_2.i_mat:HP1
sp=kernel_matmul_2.o_vec:HP1

sp=kernel_matmul_3.i_vec:HP2
sp=kernel_matmul_3.i_mat:HP2
sp=kernel_matmul_3.o_vec:HP2
```

`connectivity.cfg`ファイルは`mkubos_swan/swan_system_hw_link`ディレクトリに置きます。`swan_system_hw_link`を右クリックし、`C/C++ Build Setting`を開き、`Setting`で`V++ Dernel Linker`の`Miscellaneous`をクリックします。右側にある`Other flags`の横の緑の＋のボタン（`Add`ボタンです。下の画像を参照してください）を押すと、ウィンドウが出てくるので、空欄に以下のように記入してコンパイルオプションに追加してください。  
```bash
--config ../connectivity.cfg
```
 
<img width="625" hight="720" src="https://github.com/user-attachments/assets/815e8201-f8f8-4eaf-a8a4-7301fbde2f6d">  
<img width="625" hight="720" src="https://github.com/user-attachments/assets/24e16c69-3cca-4ce9-809e-71117365fc59">  

`OK`ボタンを押してウィンドウを閉じます。Settingウィンドウの下の方にある`Apply and Close`ボタンを押してオプションを反映させます。  

[swan_system_hw_link]ディレクトリを右クリックして、[Clean Project]を選択して、途中ファイルを削除してください。  
[MKUBOS上で言語モデルを動かす](https://github.com/takgto/exercise/wiki/MKUBOS%E4%B8%8A%E3%81%A7%E8%A8%80%E8%AA%9E%E3%83%A2%E3%83%87%E3%83%AB%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99)の「6.ビットストリームをビルドする」でやったように、左上の[Explorer]の[swan_system_hw_link/swan_system_hw_link.prj]をクリックしてから[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてビットストリームのビルドを行ってください。  

### 2.2 ホストコード変更
ホストコードでは、Kernelを並列実行するために、QueueおよびBufferを複数用意します。  

#### ①tensor_fpga
ホストコードの`tensor_fpga.cpp`を開きます。  
matmulを並列で３つ動作させる関数を追加します。MatmulFPGAは並列化しない箇所で使うのでコメントアウトしないでください。  
以下の関数を`tensor_fpga.cpp`に追加します。MatmulFPGAの直後がいいかと思います。  
```bash
// Matmul parallel 3
// Compute the matrix multiplication of two input tensors.
// Tensor1d [dim] . Tensor2dFFNB [dim, ffn_dim] = Tensor1dFFNB [ffn_dim]
// out[i] = w[i,j] . in[j]
// Compute the matrix multiplication of two input tensors.
// Tensor1d [dim] . Tensor2dAttn [dim, dim] = Tensor1d [dim]
// out[i] = w[i,j] . in[j]
void MatmulParaFPGA(Tensor1d& out1, const Tensor1d& in1, const Tensor2dAttn& w1,
				Tensor1d& out2, /*const Tensor1d& in2,*/ const Tensor2dAttn& w2,
				Tensor1d& out3, /*const Tensor1d& in3,*/ const Tensor2dAttn& w3,
                cl::CommandQueue& q1, cl::Kernel kernel_matmul_1, float* ptr_a1, float* ptr_b1, float* ptr_result1, cl::Buffer buffer_a1, cl::Buffer buffer_b1, cl::Buffer buffer_result1,
                cl::CommandQueue& q2, cl::Kernel kernel_matmul_2, float* ptr_a2, float* ptr_b2, float* ptr_result2, cl::Buffer buffer_a2, cl::Buffer buffer_b2, cl::Buffer buffer_result2,
                cl::CommandQueue& q3, cl::Kernel kernel_matmul_3, float* ptr_a3, float* ptr_b3, float* ptr_result3, cl::Buffer buffer_a3, cl::Buffer buffer_b3, cl::Buffer buffer_result3
                ) {
  for (int i = 0; i < kDim; i++) {
    ptr_a1[i] = in1[i];
    ptr_a2[i] = in1[i];
    ptr_a3[i] = in1[i];
  }
  for (int i = 0; i < kDim; i++) {
    for (int j = 0; j < kDim; j++) {
      ptr_b1[i * kDim + j] = w1[i][j];
      ptr_b2[i * kDim + j] = w2[i][j];
      ptr_b3[i * kDim + j] = w3[i][j];
    }
  }
  q1.enqueueMigrateMemObjects({buffer_a1, buffer_b1}, 0);
  q2.enqueueMigrateMemObjects({buffer_a2, buffer_b2}, 0);
  q3.enqueueMigrateMemObjects({buffer_a3, buffer_b3}, 0);
  kernel_matmul_1.setArg(3, kDim);
  kernel_matmul_1.setArg(4, kDim);
  kernel_matmul_2.setArg(3, kDim);
  kernel_matmul_2.setArg(4, kDim);
  kernel_matmul_3.setArg(3, kDim);
  kernel_matmul_3.setArg(4, kDim);

  cl::Event event1, event2, event3;
  q1.enqueueTask(kernel_matmul_1, nullptr, &event1);
  q2.enqueueTask(kernel_matmul_2, nullptr, &event2);
  q3.enqueueTask(kernel_matmul_3, nullptr, &event3);
  q1.enqueueMigrateMemObjects({buffer_result1}, CL_MIGRATE_MEM_OBJECT_HOST);
  q2.enqueueMigrateMemObjects({buffer_result2}, CL_MIGRATE_MEM_OBJECT_HOST);
  q3.enqueueMigrateMemObjects({buffer_result3}, CL_MIGRATE_MEM_OBJECT_HOST);
  event1.wait();
  event2.wait();
  event3.wait();
  for (int i = 0; i < kDim; i++) {
    out1[i] = ptr_result1[i];
    out2[i] = ptr_result2[i];
    out3[i] = ptr_result3[i];
  }
}
```

`tensor_fpga.cpp`を保存して閉じたら、`tensor_fpga.hpp`を開きます。  
ヘッダファイル`tensor_fpga.hpp`には`tensor_fpga.cpp`にある関数の宣言が書いてあります。MatmulParaFPGAの関数の宣言も`tensor_fpga.hpp`に追加します。  
以下の宣言を追加してください。これも元の関数と同じ場所がいいので、MatmulFPGAの直後に追加するのがいいと思います。  
```bash
void MatmulParaFPGA(Tensor1d& out1, const Tensor1d& in1, const Tensor2dAttn& w1,
				Tensor1d& out2, /*const Tensor1d& in2,*/ const Tensor2dAttn& w2,
				Tensor1d& out3, /*const Tensor1d& in3,*/ const Tensor2dAttn& w3,
                cl::CommandQueue& q1, cl::Kernel kernel_matmul_1, float* ptr_a1, float* ptr_b1, float* ptr_result1, cl::Buffer buffer_a1, cl::Buffer buffer_b1, cl::Buffer buffer_result1,
                cl::CommandQueue& q2, cl::Kernel kernel_matmul_2, float* ptr_a2, float* ptr_b2, float* ptr_result2, cl::Buffer buffer_a2, cl::Buffer buffer_b2, cl::Buffer buffer_result2,
                cl::CommandQueue& q3, cl::Kernel kernel_matmul_3, float* ptr_a3, float* ptr_b3, float* ptr_result3, cl::Buffer buffer_a3, cl::Buffer buffer_b3, cl::Buffer buffer_result3);
```
`tensor_fpga.hpp`を保存して閉じます。  

#### ② decode
`decode.cpp`を開きます。  
引数を修正します。  
`cl::CommandQueue q,`に追加して、３つのQueueを追加します。  
```bash
cl::CommandQueue q1, cl::CommandQueue q2, cl::CommandQueue q3, 
```
`cl::Kernel kernel_matmul,`は元の`kernel_matmul`は削除して、３つに増やします。  
```bash
cl::Kernel kernel_matmul_1, cl::Kernel kernel_matmul_2, cl::Kernel kernel_matmul_3,
```
`matmul`用のバッファとその結果用のバッファを用意します。  

```bash
float* ptr_a_1, float* ptr_b_1, float* ptr_result_1,
float* ptr_a_2, float* ptr_b_2, float* ptr_result_2,
float* ptr_a_3, float* ptr_b_3, float* ptr_result_3,
```
```bash
cl::Buffer buffer_a_1, cl::Buffer buffer_b_1, cl::Buffer buffer_result_1,
cl::Buffer buffer_a_2, cl::Buffer buffer_b_2, cl::Buffer buffer_result_2,
cl::Buffer buffer_a_3, cl::Buffer buffer_b_3, cl::Buffer buffer_result_3
```
引数の最後には`,`はつけてはいけません。なので、上の`buffer_result_3`の後には`,`がないです。代わりに、`buffer_result2`の後に`,`をつけてください。  
ヘッダファイル`decode.hpp`や`main.cpp`の`decode`関数の記述箇所と引数の順序が違うと、FPGA上で動かした時に`Segmentatiom fault`という表示が出るので気を付けてください。  

以上で引数の修正が完了しました。  

`matmul`の関数呼び出しを変更します。58行目付近の`MatmulFPGA`を３回呼び出しているところを削除（コメントアウト）して、matmulを並列で行う関数`MatmulParaFPGA`を追加します。  
```bash
	MatmulParaFPGA(ctx.attn_wqx[i_layer], ctx.attn_norm[i_layer], w.attn_wq[i_layer],
					ctx.attn_wkx[i_layer], /*ctx.attn_norm[i_layer],*/ w.attn_wk[i_layer],
					ctx.attn_wvx[i_layer], /*ctx.attn_norm[i_layer],*/ w.attn_wv[i_layer],
					q1, kernel_matmul_1, ptr_a_1, ptr_b_1, ptr_result_1,buffer_a_1, buffer_b_1, buffer_result_1,
					q2, kernel_matmul_2, ptr_a_2, ptr_b_2, ptr_result_2,buffer_a_2, buffer_b_2, buffer_result_2,
					q3, kernel_matmul_3, ptr_a_3, ptr_b_3, ptr_result_3,buffer_a_3, buffer_b_3, buffer_result_3);
```

上記の並列化したい箇所以外のmatmulFPGAを呼び出しているところで、kernel_matmulではなくkernel_matmul_1を使うように変更します。  
例えば、以下のようにMatmulFPGAを呼び出しているところがあります。  
```bash
    MatmulFPGA(ctx.attn_out[i_layer], ctx.attn_val[i_layer], w.attn_wo[i_layer],
```
４か所あります。以下のように引数を変更してください。  
```bash
               q1, kernel_matmul_1, ptr_a_1, ptr_b_1, ptr_result_1, buffer_a_1, buffer_b_1,
               buffer_result_1);
```
`decode.cpp`を保存して閉じます。  

`decode.hpp`を開きます。ここに関数`Decode`の宣言があるので、`decode.cpp`と合わせます。  
```bash
void Decode(int tok, int pos, const Tensor1d& ctx_input,
            Tensor3dCache& ctx_k_cache, Tensor3dCache& ctx_v_cache,
            Tensor1d& ctx_final_norm, const Weights& w
#ifndef USE_CPU_ONLY
            ,
			cl::CommandQueue q,
			cl::CommandQueue q1, cl::CommandQueue q2, cl::CommandQueue q3,
			cl::Kernel kernel_matmul_1, cl::Kernel kernel_matmul_2, cl::Kernel kernel_matmul_3,
			cl::Kernel kernel_mul,
			cl::Kernel kernel_rmsnorm, cl::Kernel kernel_softmax,
			cl::Kernel kernel_add, cl::Kernel kernel_rope,
			float* ptr_a, float* ptr_b, float* ptr_c, float* ptr_d, float* ptr_result, float* ptr_result2,
			float* ptr_a_1, float* ptr_b_1, float* ptr_result_1,
			float* ptr_a_2, float* ptr_b_2, float* ptr_result_2,
			float* ptr_a_3, float* ptr_b_3, float* ptr_result_3,
			cl::Buffer buffer_a, cl::Buffer buffer_b,
			cl::Buffer buffer_c, cl::Buffer buffer_d, cl::Buffer buffer_result,
			cl::Buffer buffer_result2,
			cl::Buffer buffer_a_1, cl::Buffer buffer_b_1, cl::Buffer buffer_result_1,
			cl::Buffer buffer_a_2, cl::Buffer buffer_b_2, cl::Buffer buffer_result_2,
			cl::Buffer buffer_a_3, cl::Buffer buffer_b_3, cl::Buffer buffer_result_3
#endif // USE_CPU_ONLY
);
```
`decode.hpp`を保存して閉じます。  

#### ③ main
`main.cpp`を開きます。  
161行目付近の`cl::Kernel kernel_matmul;`を削除（コメントアウト）して、代わりに３つに増やします。また、キューを追加します。  
```bash
  cl::CommandQueue q1;
  cl::CommandQueue q2;
  cl::CommandQueue q3;
  cl::Kernel kernel_matmul_1;
  cl::Kernel kernel_matmul_2;
  cl::Kernel kernel_matmul_3;
```
216行目付近にOpenCLのコマンドキューを生成している記述があります。これを`q1`、`q2`、`q3`の分、追加します。  
`q1`の例を示します。  
```bash
    OCL_CHECK(err, q1 = cl::CommandQueue(context, device,
                                            CL_QUEUE_PROFILING_ENABLE, &err));
```
226行目付近に`kernel_matmul`を生成している記述があります。これを削除して、`kernel_matmul_1`、`kernel_matmul_2`、`kernel_matmul_3`を追加します。  
`kernel_matmul_1`の例を示します。  
```bash
      OCL_CHECK(err,
                kernel_matmul_1 = cl::Kernel(program, "kernel_matmul:{kernel_matmul_1}", &err));
      std::cout << "load : kernel_matmul_1" << std::endl;
```
251行目付近にバッファを生成している記述があります。`Matmul`用のバッファを追加で生成します。  
`kernel_matmul_1`用のバッファの記述例を示します。`kernel_matmul_2`、`kernel_matmul_3`用の記述も作って追加してください。  
```bash
  // Matmul Buffer 1
  OCL_CHECK(err, cl::Buffer buffer_a_1(context, CL_MEM_READ_ONLY, size_in_bytes,
                                       NULL, &err));
  OCL_CHECK(err, cl::Buffer buffer_b_1(context, CL_MEM_READ_ONLY,
                                  size_in_bytes * size_in_bytes, NULL, &err));
  OCL_CHECK(err, cl::Buffer buffer_result_1(context, CL_MEM_WRITE_ONLY,
                                            size_in_bytes, NULL, &err));
```
270行目付近に`kernel_matmul`の引数を設定している記述があるので、これを削除して代わりに`kernel_matmul_1`、`kernel_matmul_2`、`kernel_matmul_3`の引数を割り当てます。  
`kernel_matmul_1`の記述例を示します。`kernel_matmul_2`、`kernel_matmul_3`用の記述も作って追加してください。  
```bash
	OCL_CHECK(err, err = kernel_matmul_1.setArg(0, buffer_a_1));
	OCL_CHECK(err, err = kernel_matmul_1.setArg(1, buffer_b_1));
	OCL_CHECK(err, err = kernel_matmul_1.setArg(2, buffer_result_1));
	OCL_CHECK(err, err = kernel_matmul_1.setArg(3, swan::kDim));
	OCL_CHECK(err, err = kernel_matmul_1.setArg(4, swan::kDim));
```
296行目付近で、バッファのポインタを宣言しています。追加したバッファのポインタの宣言を追加します。  
以下の記述を追加してください。
```bash
  float* ptr_a_1;
  float* ptr_b_1;
  float* ptr_result_1;
  float* ptr_a_2;
  float* ptr_b_2;
  float* ptr_result_2;
  float* ptr_a_3;
  float* ptr_b_3;
  float* ptr_result_3;
```
バッファをマップしてポインタを格納します。CPUがFPGAのメモリを読み書きできるようになります。  
既に記述されている他のバッファを参考に、`q1`、`q2`、`q3`についてマップします。  
例えば、`q1`については`ptr_a_1`、`ptr_b_1`、`ptr_result_1`を設定します。  
`q1`についての例を示します。  
```bash
  OCL_CHECK(err, ptr_a_1 = (float*)q1.enqueueMapBuffer(
                     buffer_a_1, CL_TRUE, CL_MAP_WRITE, 0, size_in_bytes, NULL,
                     NULL, &err));
  OCL_CHECK(err, ptr_b_1 = (float*)q1.enqueueMapBuffer(
                     buffer_b_1, CL_TRUE, CL_MAP_WRITE, 0,
                     size_in_bytes * size_in_bytes, NULL, NULL, &err));
  OCL_CHECK(err, ptr_result_1 = (float*)q1.enqueueMapBuffer(
                     buffer_result_1, CL_TRUE, CL_MAP_READ, 0, size_in_bytes,
                     NULL, NULL, &err));
```
339行目付近に`Decode`関数があるので、引数を書き換えます。  
```bash
    swan::Decode(token, pos, ctx_input, ctx_k_cache, ctx_v_cache,
                 ctx_final_norm, weights
#ifndef USE_CPU_ONLY
                ,
                q,
		q1, q2, q3,
		kernel_matmul_1, kernel_matmul_2, kernel_matmul_3,
		kernel_mul,
		kernel_rmsnorm, kernel_softmax,
                kernel_add, kernel_rope,
		ptr_a, ptr_b, ptr_c, ptr_d, ptr_result, 
		ptr_a_1, ptr_b_1, ptr_result_1,
		ptr_a_2, ptr_b_2, ptr_result_2,
		ptr_a_3, ptr_b_3, ptr_result_3,
                ptr_result2,
		buffer_a, buffer_b,
                buffer_c, buffer_d, buffer_result,
		buffer_result2,
		buffer_a_1, buffer_b_1, buffer_result_1,
		buffer_a_2, buffer_b_2, buffer_result_2,
		buffer_a_3, buffer_b_3, buffer_result_3
#endif // USE_CPU_ONLY
    );
```

396行目付近のメモリをアンマップしているところも更新します。以下のような記述があります。  
```bash
  // 8. Flush OpenCL Device Memory
  OCL_CHECK(err, err = q.enqueueUnmapMemObject(buffer_a, ptr_a));
  OCL_CHECK(err, err = q.enqueueUnmapMemObject(buffer_b, ptr_b));
  OCL_CHECK(err, err = q.enqueueUnmapMemObject(buffer_result, ptr_result));
  OCL_CHECK(err, err = q.finish());
```
ここに、以下の記述を追加します。
```bash
  OCL_CHECK(err, err = q1.enqueueUnmapMemObject(buffer_a_1, ptr_a_1));
  OCL_CHECK(err, err = q1.enqueueUnmapMemObject(buffer_b_1, ptr_b_1));
  OCL_CHECK(err, err = q1.enqueueUnmapMemObject(buffer_result_1, ptr_result_1));

  OCL_CHECK(err, err = q2.enqueueUnmapMemObject(buffer_a_2, ptr_a_2));
  OCL_CHECK(err, err = q2.enqueueUnmapMemObject(buffer_b_2, ptr_b_2));
  OCL_CHECK(err, err = q2.enqueueUnmapMemObject(buffer_result_2, ptr_result_2));

  OCL_CHECK(err, err = q3.enqueueUnmapMemObject(buffer_a_3, ptr_a_3));
  OCL_CHECK(err, err = q3.enqueueUnmapMemObject(buffer_b_3, ptr_b_3));
  OCL_CHECK(err, err = q3.enqueueUnmapMemObject(buffer_result_3, ptr_result_3));

  OCL_CHECK(err, err = q1.finish());
  OCL_CHECK(err, err = q2.finish());
  OCL_CHECK(err, err = q3.finish());
```
`main.cpp`を保存すれば、ソースコードの変更は完了です。  

[MKUBOS上で言語モデルを動かす](https://github.com/takgto/exercise/wiki/MKUBOS%E4%B8%8A%E3%81%A7%E8%A8%80%E8%AA%9E%E3%83%A2%E3%83%87%E3%83%AB%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99)の「7. ホストプログラムをビルドする」と同様に、左上のExplorerのswan/swan.prjをダブルクリックした後、[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてホストプログラムをビルドしてください。  


### 2.3 実行
ビルドが完了したら、更新したビットストリームと実行ファイルをMKUBOSに送ります。  
* mkubos_swan/swan/Hardware/swan
* mkubos_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bin にリネームしたもの

swan.dtboとmodelディレクトリは変更の必要はありません。  
ハードウェアを生成後、swan on FPGAを実行し、速度を比較してみてください。  

## 3. matmul分割
さらなる効率化のために、以下のようなPartitioningという考え方を使って、行列ｘベクトル乗算内部の並列化を行い、高速化を目指します。  
https://github.com/Xilinx/xup_high_level_synthesis_design_flow/blob/main/source/matmult/notebook/matmul_part2.ipynb  

以下にPartitioningの簡単な概念図を示します。Matrixを分割し、ベクトルを複製することで、内部の累積加算動作の並列化を行います。  
![image](https://github.com/user-attachments/assets/0649753a-73fc-4cb1-bd97-41da0d7c30d3)  
  
本件では、FPGA内部のリソースの限界から、以下の２つの行列ｘベクトル乗算のPartitioningを行いました。
1. (288,288) matrix × (288,) vector  
2. (768,288) matrix × (288,) vector  
※Swan内部には、(288,768) matrix × (768,) vectorの乗算もありますが、FPGA内部リソースの限界のため、この演算はCPUに実行させます。  

### 3.1 コンパイルオプションの削除
並列化で追加したハードウェアファンクションの複製を削除します。  
`swan_system_hw_link`を右クリックし、`C/C++ Build Setting`を開き、`Setting`で`V++ Dernel Linker`の`Miscellaneous`をクリックします。右側にある`--config ../connectivity.cfg`を選択して先程の`Add...`ボタンの隣に赤いバツの`Delete`ボタンがあります。これを押して設定を削除します。`Apply and Close`を押して設定を反映させます。  

### 3.2 kernel_matmul_pt_288x
新しいmatmulのソースコードを作ります。  
`kernel_matmul_pt_288x.cpp`というファイルを新規作成します。  
`kernel_matmul_pt_288x.cpp`というファイルを`swan_kernels/src`に作ると、自動的にProjectにインポートされます。または、Projectとは無関係のディレクトリでソースコードを作成してインポートします。どちらでもいいですが、直接`swan_kernels/src`に作るとVitis上でファイルを削除すると元のファイルも削除されるので気を付けてください。  
`kernel_matmul_pt_288x.cpp`は内容を以下のようにしてください。  
```bash
#ifndef USE_CPU_ONLY

#include <hls_stream.h>
#include <stdint.h>
#include <hls_vector.h>

#define BLK_ROW 96
#define COLSIZE 288
#define MAX_ROW_SIZE 768
#define MAX_COL_SIZE 288
#define MAX_BLK_NUM  MAX_ROW_SIZE/BLK_ROW	// 8
#define MAX_BLK_NUM_HALF MAX_BLK_NUM/2	// 4
#define MAX_BLK_NUM_URAM 1	// 1
#define MAX_BLK_NUM_BRAM (MAX_BLK_NUM-MAX_BLK_NUM_URAM)	// 8-1=6

extern "C" {
void kernel_matmul_pt_288x(float* i_vec, float* i_mat, float* o_vec, int row) {
#pragma HLS INTERFACE m_axi port = i_vec bundle = gmem0 // max_read_burst_length=256 max_write_burst_length=256 depth=1024
#pragma HLS INTERFACE m_axi port = i_mat bundle = gmem1 // max_read_burst_length=256 max_write_burst_length=256 depth=1024*1024
#pragma HLS INTERFACE m_axi port = o_vec bundle = gmem1 // max_read_burst_length=256 max_write_burst_length=256 depth=1024
#pragma HLS INTERFACE s_axilite port=row  bundle=CTRL
#pragma HLS INTERFACE s_axilite port=return bundle=CTRL

	int blk_num = row / BLK_ROW;	// 3 or 8
	// Buffers
	float vec_buf[MAX_BLK_NUM][MAX_COL_SIZE];
	float split_buf[MAX_BLK_NUM][BLK_ROW][MAX_COL_SIZE];
	float out_buf[BLK_ROW][MAX_BLK_NUM];
//
#pragma HLS BIND_STORAGE variable=vec_buf type=RAM_T2P impl=uram
#pragma HLS BIND_STORAGE variable=out_buf type=RAM_T2P impl=uram

	SWEEP_VEC:
	// Load Vector (replicate)
	for (int i=0; i<blk_num; i++){
//#pragma HLS DATAFLOW
		// ------ Read Vector ------
		LOAD_VEC:
		//for (int v_i=0; v_i<col; v_i++){
		for (int v_i=0; v_i<COLSIZE; v_i++){
#pragma HLS PIPELINE
			vec_buf[i][v_i] = i_vec[v_i];
		}
		// Load Matrix (Split)
		// ------ Read Matrix ------
		READ_MAT:
		for (int mr_i=0; mr_i<BLK_ROW; mr_i++){
			for (int m_i=0; m_i<COLSIZE; m_i++){
#pragma HLS PIPELINE
				split_buf[i][mr_i][m_i] = i_mat[(i*BLK_ROW + mr_i)*COLSIZE + m_i];
			}
		}
		// Compute multiply
		// ------ Compute ------
		COMPUTE_MULT:
		for (int c_i=0; c_i<BLK_ROW; c_i++){
			float c_tmp = 0;
#pragma HLS PIPELINE
			COMPUTE_ELE:
			for (int c_j=0; c_j<COLSIZE; c_j++){
#pragma HLS UNROLL
				c_tmp += split_buf[i][c_i][c_j] * vec_buf[i][c_j];
			}
			out_buf[c_i][i] = c_tmp;
		}
		// Output
		// ------ Write result ------
		WRITE_RESULT:
		for (int w_i=0; w_i<BLK_ROW; w_i++){
#pragma HLS PIPELINE
			int new_col = i*BLK_ROW + w_i;
			o_vec[new_col] = out_buf[w_i][i];
		}
	}
}
}

#endif // USE_CPU_ONLY

```

`kernel_matmul_pt_288x.cpp`を保存します。  

FPGAは`kernel_matmul_pt_288x`で容量がいっぱいになってしまうので、カーネルを`kernel_matmul_pt_288x`だけにします。他の機能はCPUで行います。  
[swan_kernels]タブで、現在追加されているカーネルをクリックして選択します。Shiftキーで複数選択できます。バツのアイコン[Remove]を押してカーネルを削除します。  
![image](https://github.com/user-attachments/assets/c4305874-49cf-4584-b639-6bc10fb418a0)  
カーネルが消えたら、丸いアイコンの[Add Hardware Functions]を押して、`kernel_matmul_pt_288x`を追加します。[Hardware Functions]のところに出てきたら、[swan_system_hw_link]タブに移動して、`kernel_matmul_pt_288x`の[Compute Unit]が`1`になっていることを確認します。万が一違っていたら`1`にしてください。  
[swan_system_hw_link]ディレクトリを右クリックして、[Clean Project]を選択して、途中ファイルを削除します。その後、`swan_system_hw_link.prj`をビルドしてください。  

### 3.3 ホストコード変更
#### ① tensor_fpga
`tensor_fpga.cpp`を開き、2. で追加した関数`MatmulParaFPGA`の次、232行目付近に、以下のような関数`MatmulPt288x288`と`MatmulPt288x768`を追加します。  
```bash
// Compute the matrix multiplication of two input tensors.
// Tensor1d [dim] . Tensor2dAttn [dim, dim] = Tensor1d [dim]
// out[i] = w[i,j] . in[j]
void MatmulPt288x288(Tensor1d& out, const Tensor1d& in, const Tensor2dAttn& w,
                cl::CommandQueue q, cl::Kernel kernel_matmul_pt_288x, float* ptr_a,
                float* ptr_b, float* ptr_result, cl::Buffer buffer_a,
                cl::Buffer buffer_b, cl::Buffer buffer_result) {
  for (int i = 0; i < kDim; i++) {
    ptr_a[i] = in[i];
  }
  for (int i = 0; i < kDim; i++) {
    for (int j = 0; j < kDim; j++) {
      ptr_b[i * kDim + j] = w[i][j];
    }
  }
  q.enqueueMigrateMemObjects({buffer_a, buffer_b}, 0);
  kernel_matmul_pt_288x.setArg(3, kDim);
  // kernel_matmul.setArg(4, kDim);
  q.enqueueTask(kernel_matmul_pt_288x);
  q.enqueueMigrateMemObjects({buffer_result}, CL_MIGRATE_MEM_OBJECT_HOST);
  q.finish();
  for (int i = 0; i < kDim; i++) {
    out[i] = ptr_result[i];
  }
}
// Compute the matrix multiplication of two input tensors.
// Tensor1dFFNB [ffn_dim] . Tensor2dFFNA [ffn_dim, dim] = Tensor1dFFNB [ffn_dim]
// out[i] = w[i,j] . in[j]
void MatmulPt288x768(Tensor1dFFNB& out, const Tensor1d& in, const Tensor2dFFNA& w,
                cl::CommandQueue q, cl::Kernel kernel_matmul_pt_288x, float* ptr_a,
                float* ptr_b, float* ptr_result, cl::Buffer buffer_a,
                cl::Buffer buffer_b, cl::Buffer buffer_result) {
  for (int i = 0; i < kDim; i++) {
    ptr_a[i] = in[i];
  }
  for (int i = 0; i < kFFNDim; i++) {
    for (int j = 0; j < kDim; j++) {
      ptr_b[i * kDim + j] = w[i][j];
    }
  }
  q.enqueueMigrateMemObjects({buffer_a, buffer_b}, 0);
  kernel_matmul_pt_288x.setArg(3, kFFNDim);
  // kernel_matmul.setArg(4, kFFNDim);
  q.enqueueTask(kernel_matmul_pt_288x);
  q.enqueueMigrateMemObjects({buffer_result}, CL_MIGRATE_MEM_OBJECT_HOST);
  q.finish();
  for (int i = 0; i < kFFNDim; i++) {
    out[i] = ptr_result[i];
  }
}
```

`tensor_fpga.hpp`に`MatmulPt288x288`と`MatmulPt288x768`を追加します。  
```bash
// Added
void MatmulPt288x288(Tensor1d& out, const Tensor1d& in, const Tensor2dAttn& w,
                cl::CommandQueue q, cl::Kernel kernel_matmul_pt_288x, float* ptr_a,
                float* ptr_b, float* ptr_result, cl::Buffer buffer_a,
                cl::Buffer buffer_b, cl::Buffer buffer_result);
void MatmulPt288x768(Tensor1dFFNB& out, const Tensor1d& in, const Tensor2dFFNA& w,
                cl::CommandQueue q, cl::Kernel kernel_matmul_pt_288x, float* ptr_a,
                float* ptr_b, float* ptr_result, cl::Buffer buffer_a,
                cl::Buffer buffer_b, cl::Buffer buffer_result);
```

#### ② decode
`decode.cpp`を開きます。  
まずは、関数`Decode`の引数を変更します。  
`#ifndef USE_CPU_ONLY`から`#endif // USE_CPU_ONLY`までの間の引数は、以下のものだけ残してコメントアウトか削除してください。  
* cl::CommandQueue q
* float* ptr_a
* float* ptr_b
* float* ptr_result
* cl::Buffer buffer_a
* cl::Buffer buffer_b
* cl::Buffer buffer_result

そして、`kernel_matmul_pt_288x`を追加します。
```bash
cl::Kernel kernel_matmul_pt_288x,
```
追加場所は`#ifndef USE_CPU_ONLY`から`#endif // USE_CPU_ONLY`までの間ならどこでもいいですが、kernelを宣言していた辺り（`q`の下、`kernel_~`をコメントアウトしている場合はその直後）に追加するのがいいです。  

79行目付近にある`MatmulParaFPGA`をコメントアウトします。  
代わりに、`MatmulPt288x288`を３つ追加してください。  
`MatmulPt288x288`の最初の３つの引数`Tensor1d& out`、`const Tensor1d& in`、`const Tensor2dAttn& w`は、対応する`MatmulFPGA`やCPUの`Matmul`の引数を参考に記述してみてください。  
例として、1つめの`MatmulPt288x288`の引数は以下のようになります。  
```bash
	MatmulPt288x288(ctx.attn_wqx[i_layer], ctx.attn_norm[i_layer],
               w.attn_wq[i_layer], q, kernel_matmul_pt_288x, ptr_a, ptr_b, ptr_result,
               buffer_a, buffer_b, buffer_result);
```

144行目の`MatmulFPGA`もコメントアウトして`MatmulPt288x288`を代わりに追加します。  
```bash
    MatmulPt288x288(ctx.attn_out[i_layer], ctx.attn_val[i_layer], w.attn_wo[i_layer],
               q, kernel_matmul_pt_288x, ptr_a, ptr_b, ptr_result, buffer_a, buffer_b,
               buffer_result);
```

173行目と182行目の`MatmulFPGA`はコメントアウトしたら`MatmulPt288x768`を代わりに追加します。  
173行目の方の`MatmulPt288x768`は以下のようにしてください。  
```bash
    MatmulPt288x768(ctx.ffn_w1x[i_layer], ctx.ffn_norm[i_layer], w.ffn_w1[i_layer],
               q, kernel_matmul_pt_288x, ptr_a, ptr_b, ptr_result, buffer_a, buffer_b,
               buffer_result);
```
182行目の方は自分で考えてみてください。  

203行目の`MatmulFPGA`はFPGA内部リソース不足のため、CPUでやります。  
コメントアウトして、`Matmul`を代わりに追加してください。  
`#else`の下に`Matmul`という関数を呼び出しています。これは一番最初に試したswanをCPUのみで動かすときに実行される関数です。  
今はFPGAで動作させるので`#ifndef`の方が呼ばれています。ここに`#else`と同じ`Matmul`を書けば、`Matmul`はCPUで実行されます。  

これで`MatmulFPGA`の変更は終わりましたが、内部リソースが足りないため、他の計算はCPUでやります。  
以下の関数を203行目の`Matmul`と同様に変更してください。  
* 61行目付近の`RMSNormFPGA`  
* 94行目付近の`RoPE`
* 122行目付近の`Mul`
* 130行目付近の`Softmax`
* 153行目付近の`Add`
* 164行目付近の`RMSNorm`
* 194行目付近の`Mul`
* 212行目付近の`Add`
* 222行目付近の`RMSNorm`

`decode.hpp`の`Decode`の引数も、`decode.cpp`と一致するように変更してください。  

#### ③ main
`main.cpp`を変更します。並列化後の`main.cpp`を開きます。  

162行目付近の、並列化で追加したCommandQueueの`q1`、`q2`、`q3`の宣言をコメントアウトします。  
その直後の追加したカーネルの宣言`kernel_matmul_1`、`kernel_matmul_2`、`kernel_matmul_3`もコメントアウトします。  
CPUで行う`kernel_mul`、`kernel_rmsnorm`、`kernel_softmax`、`kernel_add`、`kernel_rope`もコメントアウトします。  
代わりに、`kernel_matmul_pt_288x`の宣言を追加します。  
```bash
  cl::Kernel kernel_matmul_pt_288x;
```

225行目付近のCommandQueueの初期化もコメントアウトします。  
コメントアウトの例です。
```bash
//    OCL_CHECK(err, q1 = cl::CommandQueue(context, device,
//                                            // CL_QUEUE_PROFILING_ENABLE, &err));
//                                            CL_QUEUE_PROFILING_ENABLE  /*| CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE*/, &err));
```
`q1`、`q2`、`q3`をコメントアウトします。  

241行目付近のカーネルの初期化もコメントアウトします。  
`kernel_matmul_1`、`kernel_matmul_2`、`kernel_matmul_3`と`kernel_mul`、`kernel_rmsnorm`、`kernel_softmax`、`kernel_add`、`kernel_rope`をコメントアウトします。  
代わりに、`kernel_matmul_pt_288x`の初期化を追加します。  
```bash
      OCL_CHECK(err,
                kernel_matmul_pt_288x = cl::Kernel(program, "kernel_matmul_pt_288x", &err));
      std::cout << "load : kernel_matmul_pt_288x" << std::endl;
```

278行目付近のバッファの生成の不要なものはコメントアウトします。  
`buffer_a`、`buffer_b`、`buffer_result`以外はコメントアウトします。  

310行目付近のカーネルに引数を指定しているところは、今記述してあるものは全てコメントアウトして、`kernel_matmul_pt_288x`のものを追加します。  
```bash
	OCL_CHECK(err, err = kernel_matmul_pt_288x.setArg(0, buffer_a));
	OCL_CHECK(err, err = kernel_matmul_pt_288x.setArg(1, buffer_b));
	OCL_CHECK(err, err = kernel_matmul_pt_288x.setArg(2, buffer_result));
	OCL_CHECK(err, err = kernel_matmul_pt_288x.setArg(3, swan::kDim));
```

359行目付近からのポインタの宣言と、375行目付近からの初期化も、`ptr_a`、`ptr_b`、`ptr_result`以外はコメントアウトします。  

443行目付近に`Decode`の引数があるので、不要なものを削除します。`decode.cpp`で書いた`Decode`に合わせて、`#ifndef USE_CPU_ONLY`から`#endif // USE_CPU_ONLY`までの間の引数は、以下のものだけ残してコメントアウトか削除してください。  
* q
* ptr_a
* ptr_b
* ptr_result
* buffer_a
* buffer_b
* buffer_result

`Decode`の引数と同じ位置に`kernel_matmul_pt_288x`の引数を追加してください。  
```bash
kernel_matmul_pt_288x,
```

508行目付近のバッファ開放を、`q`以外コメントアウトします。  
525行目付近、finishも`q`以外コメントアウトします。  

`main.cpp`を保存すれば、ソースコードの変更は完了です。  

[MKUBOS上で言語モデルを動かす](https://github.com/takgto/exercise/wiki/MKUBOS%E4%B8%8A%E3%81%A7%E8%A8%80%E8%AA%9E%E3%83%A2%E3%83%87%E3%83%AB%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99)の「7. ホストプログラムをビルドする」や並列化と同様に、左上のExplorerのswan/swan.prjをダブルクリックした後、[Build] ボタン（金槌アイコン）![image](https://github.com/user-attachments/assets/80c197dd-46c2-4a59-9e2e-2b986ab15142)をクリックしてホストプログラムをビルドしてください。  

### 3.4 実行
ビルドが完了したら、更新したビットストリームと実行ファイルをMKUBOSに送ります。並列化と同じです。  
* mkubos_swan/swan/Hardware/swan
* mkubos_swan/swan_system_hw_link/Hardware/binary_container_1.xclbin をbinary_container_1.bin にリネームしたもの

swan.dtboとmodelディレクトリは変更の必要はありません。  
ハードウェアを生成後、swan on FPGAを実行し、速度を比較してみてください。  