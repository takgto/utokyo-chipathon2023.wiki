このページではswanという言語モデルをVitisとVivadoを使ってKV260に実装する方法を説明します。

[言語モデルを高位合成でFPGAに実装してみた](https://zenn.dev/turing_motors/articles/82505880d27d65)  
このサイトのやり方で、KV260上で言語モデルを動作させます。必要なVitisとPetaLinuxはPC11、13、14、15、16に用意してあります。

基本的には上記サイトの通りに進めれば実装できますが、そのままやるとエラーになるところがあります。
以下に回避策を記載しておきますので、確認しつつ進めてください。

- インストールしてあるVitisとVivadoは2022.1です。サイトのやり方ではvitisコマンドに-classicオプションをつけていますが、不要です。  
また、途中にあるXilinxチュートリアルは2021.1を参照しています。BSP等は2022.1を使用し、それに伴いコマンドのパス等を変更してください。  

- FPGAによるLLM推論：Swanの章でswanのREADMEにあるコマンドがサイトには記載されていません。  
swanをクローン（git clone git@github.com:turingmotors/swan.git）してswanディレクトリに移動（cd swan）後、以下のコマンドを使用してmodelディレクトリを作ってください。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
mkdir model
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin
```
homeディレクトリにkv260_swanディレクトリを作る  
https://github.com/turingmotors/swanをクローンする  
git clone https://github.com/turingmotors/swan.git  
cd swan  
mkdir model  
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin  
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin  
