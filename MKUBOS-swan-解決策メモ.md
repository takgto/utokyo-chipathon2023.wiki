MKUBOS swan をやろうとしたけどうまく動かない時に見るページ。

# cmake がうまくいかない
とりあえずアップデートする。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt update
```  
  
そもそもcmakeがない。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt install -y build-essential cmake gfortran git libtinfo5 libncurses5
```  

  
libidn.so.11 見つからない（Ubuntu 22.04 / 24.04 以降の場合）  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
wget http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn/libidn11_1.33-2.2ubuntu2_amd64.deb
sudo dpkg -i libidn11_1.33-2.2ubuntu2_amd64.deb
rm libidn11_1.33-2.2ubuntu2_amd64.deb
```

# Vitis うまく動かない
## カスタムプラットフォームを作れない。
XSAファイルを指定しても下のOperation systemとProcesser選ぶところがグレーアウトしている時。  

Workspaceが指定できていないかも。  
→ `vitis &`すると出てくる`Vitis IDE Launcher`ウインドウで、`Workspace:`に`mkubos_custom_pkg`ディレクトリを指定できていない。  
コピーを失敗して`mkubos_custom_pkg`ディレクトリが不完全かも。  
プロジェクト作る時に間違えていたら、１回`mkubos_custom_pkg`ディレクトリを削除してコピーし直して作り直すのがいいかも。  

xsctない説。  
→ Ubuntuコンソールに`xsct`と打つとError出る。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt update
sudo apt install -y x11-utils
```

インストール後に再度`xsct`を打つとセグメンテーション違反が出るなら、以下のコマンドを使う。すると、ビルド時に`rlwrap`をスキップする。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
export XIL_CSE_SKIP_RLWRAP=1
```
`xsct`をコンソールに打ってもセグメンテーション違反は出るが、`vitis &`で起動してビルドは成功する。  

## kernelビルドできない  
Unable to load Tcl app ~ みたいなエラーが出る時。  
→tclstoreディレクトリ（キャッシュ）をクリアする。  
linuxの`$home/.Xilinx/Vivado/2022.2/XilinxTclStore`ディレクトリを削除する。

`unzip`コマンドが見つからないというエラーが出る時。  
```bash
sudo apt update
sudo apt install unzip
```

# XRTコマンド
適当な場所に移動してXRTをダウンロードする。コマンドは以下。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
wget -O xrt_202220.2.14.354_20.04-amd64-xrt.deb "https://www.xilinx.com/bin/public/openDownload?filename=xrt_202220.2.14.354_20.04-amd64-xrt.deb"
```
`xrt_202220.2.14.354_20.04-amd64-xrt.deb`というファイルができるので、それをインストールする。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt update
```
この後に、以下のコマンドを使う。  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo apt install ./xrt_202220.2.14.354_20.04-amd64-xrt.deb
```
`/opt/xilinx/xrt/`ディレクトリができる。以下のコマンドと再起動が多分必要。（再起動後にコマンド？）  

![ubuntu小](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/e46621cd-4900-4c6f-81c5-94a0b597d089)
```bash
sudo /opt/xilinx/xrt/setup.sh
```