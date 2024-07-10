[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
このサイトのやり方で、KV260上で言語モデルを動作させます。必要なVitisとPetaLinuxはPC11、13、14、15、16に用意してあります。

基本的には上記サイトの通りに進めれば実装できますが、環境が違うためそのままやるとエラーになるところがあります。
以下に回避策を記載しておきますので、確認しつつ進めてください。

- インストールしてあるVitisとVivadoは2022.1です。サイトのやり方ではvitisコマンドに-classicオプションをつけていますが、不要です。  
また、途中にあるXilinxチュートリアルは2021.1を参照しています。BSP等は2022.1を使用し、それに伴いコマンドのパス等を変更してください。



homeディレクトリにkv260_swanディレクトリを作る  
https://github.com/turingmotors/swanをクローンする  
git clone https://github.com/turingmotors/swan.git  
cd swan  
mkdir model  
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin  
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin  
