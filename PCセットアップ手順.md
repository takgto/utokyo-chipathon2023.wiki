前の人のデータなどが残っていて環境が汚れている場合に綺麗な環境をセットアップする方法を記します。

## 1. 新しいフォルダーを作る

```bash
cd
# この下のフォルダ名はなんでも良いです。
mkdir my_vitisai
```
## 2. Vitis-aiをクローンする
```bash
cd my_vitisai
git clone https://github.com/Xilinx/Vitis-AI -b 2.5 --depth 1
```
## 3. yolov3-dlabとedge-evalをクローンする
```bash
# my_vitisaiで実行する
git clone https://github.com/takgto/edge-eval
git clone https://github.com/takgto/yolov3-dlab
```
## 4. 学習済みweightをコピーする
**コピー元のパスは各個人に合わせること**
```bash
cp /mnt/c/Users/x-nics-kuroda/Downloads/work/yolov3-608_best_weights/yolov3-608_best.weights　/home/x-nics-kuroda/Vitis-AI/yolov3-dlab/work/backup
```
**学習が終わらなかった場合には、Windowsの/Users/x-nics-kuroda/Downloads/work_best_weightsにあらかじめ用意されたyolov3-608_best.weghtsをコピーする**
```bash
cp /mnt/c/Users/x-nics-kuroda/Downloads/work_best_weights/yolov3-608_best.weights /home/x-nics-kuroda/Vitis-AI/yolov3-dlab/work/backup
```
ユーザー名の`x-nics-kuroda`は`guest`の場合もあるので確認してから実行してください。
## 5. Docker起動
**PCのディスクトップ上のDocker DesktopのアイコンをダブルクリックしてDockerを起動する(数分かかる）**

docker imagesとタイプして、次のように表示されればOK

REPOSITORY            TAG       IMAGE ID       CREATED         SIZE  
my_vitis-ai-cpu       latest    2979897c870f   2 months ago    21GB  
xilinx/vitis-ai-cpu   latest    ce8bcd022376   8 months ago    18.8GB  
```bash
cd ~/Vitis-AI
./docker_run.sh my_vitis-ai-cpu:latest
```
## 6. Conda環境立ち上げ
```bash
conda activate vitis-ai-tensorflow2
```
## 7.darknet2keras
```bash
cd /workspace/yolov3-dlab/scripts_tf2
./convert_yolov3.sh
```
/workspace/yolov3-dlab/keras_modelに`dpu_yolov3-608.h5`というファイルが生成されるはずです。もし無い場合はTAにお声がけください。
## 8. quantize keras model
```bash
cd /workspace/yolov3-dlab/scripts_tf2
python my_quantizer.py -i
```
/workspace/yolov3-dlab/yolov3_quantized2に`quantized_dpu_yolov3-608.h5`というファイルが生成されるはずです。もし無い場合はTAにお声がけください。
## 9. compile model for fpga
```bash
cd /workspace/yolov3-dlab/scripts_tf2
./compile_yolov3.sh
```
/workspace/yolov3-dlab/yolov3_quantized2に、`dpu_yolov3-608.xmodel、meta.json、md5sum.txt`の３つのファイルが生成されます。これら３つのファイルは後にFPGAボードに転送します。