LLMをMKUBOS上で動作させます。  

以下のサイトを元にしています。LLMの説明や実装方法等の解説もあるので、参考にしてください。  
[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  

swanは、上記サイトの著者が作成した言語モデル（LLM）です。実行すると、英語で物語を作ってくれます。  
去年の講座では上記サイトと同様にKV260上で動作させましたが、リソースが少なく、改善が難しかったため、リソースの大きいMKUBOSに実装します。  
FPGAに実装して実行すると、PCで行った場合と比べてかなり遅いです。最後に速度が表示されるので、できるだけ早くなるよう改善してみてください。  

## 1. swan（LLM）をPCで試す。
まずは、自分のPC上でswanが動作するか確認します。  
WSLのコマンドラインに、以下のコマンドを１行ずつ入力して、GITからswanを自分のPCにクローンし、swanを実行してみてください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)  
```bash
git clone git@github.com:turingmotors/swan.git
cd swan
mkdir build && cd build
cmake ..
make
cd ..
./build/swan
```