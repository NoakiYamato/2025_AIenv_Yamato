# AI PCの引き継ぎ  
---
# 引き継ぎの対象PC

- selene (AI PC 2nd)
CPU: i7-8700K
GPU: RTX 2080 Ti
- dionysus (AI PC 3rd)
CPU: i7-8700K
GPU: RTX 2080 Ti
- uranus (AI PC 4th)
CPU: i7-9700K
GPU: RTX 2080 Ti

---
# ~~1. LDAPを使って認証を外部（QNAP）へ問い合わせる設定~~
- ユーザー側が使用予定のPCを選択してリモートデスクトップ接続
- ログインの際にQNAPからLDAPで情報を連携

## ~~1.1 必要パッケージのインストール~~
```
sudo apt update
sudo apt install -y sssd libnss-sss libpam-sss ldap-utils
```

## ~~1.2 QNAP側の情報を確認~~

## ~~1.3 SSSD設定~~
```
sudo nano /etc/sssd/sssd.conf
```

```
[sssd]
services = nss, pam
domains = default

[domain/default]
id_provider = ldap
auth_provider = ldap

ldap_uri = ldap://192.168.1.100
ldap_search_base = dc=lab,dc=local

ldap_default_bind_dn = cn=admin,dc=lab,dc=local
ldap_default_authtok = パスワード

cache_credentials = True
enumerate = True
```

## ~~1.4 パーミッション設定~~
```
sudo chmod 600 /etc/sssd/sssd.conf
```
## ~~1.5 NSS設定~~
```
sudo nano /etc/nsswitch.conf
```
```
passwd:         files sss
group:          files sss
shadow:         files sss
```
## ~~1.6 PAM設定（通常は自動）~~
```
pam-auth-update
```
## ~~1.7 ホームディレクトリ自動生成~~
```
sudo apt install -y libpam-mkhomedir
```
```
pam-auth-update
```

## ~~1.8 SSSD起動~~
```
sudo systemctl enable --now sssd
```

---
# 2. 各Ubuntuでの環境構築
- Dockerを公式手順でインストール
- hello-worldで確認
- 必要なら sudo なしで docker を使えるようにする
- AI 用の最小 Dockerfile を作る
- テストプログラムを実行する
- GPU を使うなら NVIDIA Container Toolkit を追加する


## 2.1 Dockerをインストール

```
sudo apt update
sudo apt install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo $VERSION_CODENAME) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
インストールできたか確認
```
sudo docker run hello-world
```
## 2.2 NVIDIA Container Toolkit
```
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit
```

## 2.3 DockerにGPU設定
```
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

## 2.4 GPUが見えるかテスト（超重要）

```
docker run --rm --gpus all nvidia/cuda:12.3.2-runtime-ubuntu22.04 nvidia-smi
```
ここで RTX 2080 Ti が表示されれば成功

権限がないとエラーが出る場合は下記実行後再起動して再挑戦
```
sudo usermod -aG docker $USER
```

## 2.5 PyTorch GPUテスト
```
docker run --rm -it --gpus all pytorch/pytorch:2.2.2-cuda12.1-cudnn8-runtime python
```
Pythonが立ち上がったら
```
import torch

print(torch.__version__)
print("GPU available:", torch.cuda.is_available())
print("GPU count:", torch.cuda.device_count())

if torch.cuda.is_available():
    print(torch.cuda.get_device_name(0))
```

成功例
```
GPU available: True
GPU count: 1
NVIDIA GeForce RTX 2080 Ti
```

ここまでできれば完成
Docker OK
GPU OK
PyTorch GPU OK
```
## 環境
- OS: Ubuntu 24.04.3 LTS
- CPU: i7-9700K
- GPU: RTX 2080 Ti

## Docker
- インストール済み
- hello-world: OK

## GPU
- nvidia-smi: OK

## NVIDIA Container Toolkit
- インストール済み
- runtime設定済み

## テスト結果
- CUDAコンテナ: OK
- PyTorch GPU: OK
```

## 2.6 Dockerfileの作成
今回は下記フォルダと仮定して書いている
~Desktop/dockerfiles/pytorch-jupyter
pytorch-jupyterにDockerfileとrequirements.txtを作成
workspaceという空のフォルダも作成
Dockerfileの内容
```
FROM pytorch/pytorch:2.2.2-cuda12.1-cudnn8-runtime

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

WORKDIR /workspace

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    vim \
    build-essential \
    ffmpeg \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r /tmp/requirements.txt

CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root", "--NotebookApp.token="]
```

requirements.txtの内容
```
numpy==1.26.4
scipy
matplotlib
pandas
scikit-image
scikit-learn
opencv-python
jupyterlab
ipywidgets
tqdm
pillow
seaborn
```

初回コンテナ起動の際には実行しておく．共有フォルダの設定で必要
```
mkdir -p ~/Desktop/dockerfiles/pytorch-jupyter/workspace/.home
mkdir -p ~/Desktop/dockerfiles/pytorch-jupyter/workspace/.local
mkdir -p ~/Desktop/dockerfiles/pytorch-jupyter/workspace/.cache
mkdir -p ~/Desktop/dockerfiles/pytorch-jupyter/workspace/.jupyter
```
コンテナ起動のコマンド
```
docker run --rm -it \
  --gpus all \
  --user $(id -u):$(id -g) \
  -e HOME=/workspace/.home \
  -e PYTHONUSERBASE=/workspace/.local \
  -e XDG_CACHE_HOME=/workspace/.cache \
  -e JUPYTER_CONFIG_DIR=/workspace/.jupyter \
  -p 8888:8888 \
  -v ~/Desktop/dockerfiles/pytorch-jupyter/workspace:/workspace \
  pytorch-jupyter \
  jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --ServerApp.root_dir=/workspace
```
URLが表示されるのでそれをブラウザへ入力するとJupyterLabが起動する．
あとはいつも通りプログラムの実行や編集を行う．
**🔥学習の前にGPUファンを回すことを忘れないように気をつけてください．🔥**

---
# 3. リモートデスクトップの設定
## 3.1 xrdpインストール
```
sudo apt update
sudo apt install -y xrdp
```

## 3.2 サービス起動
```
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

```
systemctl status xrdp
```
activeならOK

## 3.3 ファイアウォール設定
```
sudo ufw allow 3389
```

## 3.4 デスクトップ環境設定（重要）
XFCEをインストール
```
sudo apt install -y xfce4 xfce4-goodies
```
lightdmを選択

セッションを設定
```
echo xfce4-session > ~/.xsession
```

## 3.5 IPアドレス確認
```
ip a
```

## 接続
MacBookの場合「Windows app」をインストールする
「add PC」で「PC name」にIPアドレスを入力する．
接続の際にUbuntuのログインを行う．
terminalはXfce terminalでないと起動しない．
もしUbuntuと同じ画面を共有したい場合はVNCで接続しなければならない
「Windows app」側でログアウトしておかないと，画面を閉じてもセッションは残り続ける．
Ubuntu側とRDP側で同じアカウントでログインするとディスプレイの出力先が混同されるので注意

出力がおかしな場合はUbuntu側でセッションを終了させると良い
下記コマンドでセッションを確認
```
loginctl list-sessions
```
セッション番号c3を終了させる場合
```
loginctl terminate-session c3
```

---
# 4. smbによるフォルダ共有の設定
