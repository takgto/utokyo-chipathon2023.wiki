homeディレクトリにkv260_swanディレクトリを作る  
https://github.com/turingmotors/swanをクローンする  
git clone https://github.com/turingmotors/swan.git  
cd swan  
mkdir model  
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin -O model/stories15M.bin  
wget https://raw.githubusercontent.com/leloykun/llama2.cpp/master/tokenizer.bin -O model/tokenizer.bin  
