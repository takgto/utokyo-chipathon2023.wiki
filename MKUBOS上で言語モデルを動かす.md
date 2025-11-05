LLMをMKUBOS上で動作させます。  

以下のサイトを元にしています。LLMの説明や実装方法等の解説もあるので、参考にしてください。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  

swanは、上記サイトの著者が作成した言語モデル（LLM）です。実行すると、英語で物語を作ってくれます。  
去年の講座では上記サイトと同様にKV260上で動作させましたが、リソースが少なく、改善が難しかったため、リソースの大きいMKUBOSに実装します。  
FPGAに実装して実行すると、PCで行った場合と比べてかなり遅いです。最後に速度が表示されるので、できるだけ早くなるよう改善してみてください。  

## 0. ファイルを準備する
TAに「MKUBOS上でswanを動かしたい」と伝えてもらえたら、以下のファイルとMKUBOSの基板をお渡しします。
* sysroots.tar.gz
* mkubos_custom.zip
MKUBOSの基板には、SDカードが既に入っているので、そのカードからブートしてください。  

- 作業はUbuntuで行います。Dockerの起動は不要です。ホームにswan用のディレクトリを作って始めるといいかもしれません。
```bash
mkdir swan
```
等。  

## 1. swanのクローン
以下のコマンドでswanをクローンします。  
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
git clone git@github.com:turingmotors/swan.git
```

swanディレクトリに移動します。  
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
cd swan
```
swanのREADMEにある、以下のコマンドを使用して`model`ディレクトリを作ってください。  
![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
mkdir model
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin
```

## 2. swan（LLM）をPCで試す。
まずは、自分のPC上でswanが動作するか確認します。  
WSLのコマンドラインに、以下のコマンドを１行ずつ入力して、makeファイルを作成後、swanを実行してみてください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)  
```bash
mkdir build && cd build
cmake ..
make
cd ..
./build/swan
```

swanのソースコードの内容についてはここでは触れません。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
最初にも示したこのサイトに詳細が書かれているので読んでみてください。  

## 3. swanアプリケーションプロジェクトを作る

## 4. ビットストリームをビルドする

## 5. ホストプログラムをビルドする

## 6. MKUBOSに各種ファイルを転送する

## 7. MKUBOSににswanハードウェアを生成する

## 8. swan on FPGAを実行する