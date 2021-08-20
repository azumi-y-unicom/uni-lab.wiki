# Dockerを動かす環境を構築

## 今回の目標  
このページでは「Docker Desktop」が利用可能な状態をすることを目標とする。  
実施のサンプルとしてチュートリアルの内容をなぞってみる。  

## 前提  
こちらを実施し、WSL2を導入すること  
[Docker環境構築～①WSL2導入～](https://github.com/azumi-y-unicom/uni-lab/wiki/Docker%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%EF%BD%9E%E2%91%A0WSL2%E5%B0%8E%E5%85%A5%EF%BD%9E)

## アプリインストール
下記のURLから”Docker Desktop for Windows”のインストーラをダウンロード。  
インストーラを起動し、両方にチェックを入れてインストールをする。  
インストール後、一度サインアウトを要求されるのでLog Outボタンでサインアウトする  
<br>
[Docker Desktop for Windows インストーラー(公式)]  
https://www.docker.com/products/docker-desktop  

補足：  
Install required Windows components for WSL2  
`WSL2に必要なWindowsコンポーネントをインストールする。`

Add shortcut to desktop  
`デスクトップにショートカットを追加する。`

<br><br>

## Docker Desk Topのチュートリアル(蛇足)
* Clone  
The Getting Started project is a simple GitHub repository which contains everything you need to build an image and run it as a container.  
Clone the repository by running Git in a container.  
`始めに、イメージをビルドしてコンテナとして実行するのに必要な単純なGitプロジェクトをリポジトリーをクローンする`

※ C:\Users\＜ユーザー名＞\getting-started
にリポジトリクローンされるため不要になったら削除しても問題ない

* Build  
Now, build the image  
`イメージをビルドする`  
A Docker image is a private file system just for your container.   
It provides all the files and code your container needs.  

* Run  
Run your first container  

* Share  
Now save and share your image  
Save and share your image on Docker Hub to enable other users to easily download and run the image on any destination machine.

<br><br>

## Docker Desktopを使用する
### 初期設定（ベースのディストリビューションを指定する）  

設定マークをクリックし、「resources＞WSL Integration」を選択する  

設定の英訳  
Configure which WSL 2 distros you want to access Docker from  
`DockerにアクセスするWSL2ディストリビューションを構成します`  

Enable integration with my default WSL distro  
`デフォルトのWSLディストリビューションとの統合を有効にする`  

追加のディストリビューションとの統合を有効にします。  
`追加のディストリビューションとの統合を有効にします`　　

※　WSL2導入によって「Ubuntu」の項目が表示されるはず。  
インストールがない場合は当然なにも出ない

参考：  
https://qiita.com/KoKeCross/items/a6365af2594a102a817b#docker
  
https://dev.classmethod.jp/articles/docker-desktop-for-windows-on-wsl2/

<br><br>

# 番外
## Dockerの保存先を変える
デフォルトで”Docker Desktop”を導入したは良いものの、イメージやコンテナの格納場所として使用しているSSDの容量をゴリゴリ圧迫してきたので、
容量の豊富なHDDのドライブに変更する。  
Docker Desktop関連のファイルの格納場所は以下の通り  
| ディストリビューション | 役割 | 実体(デフォルト) |
| ---- | ---- | ---- |
| docker-desktop | Dockerを動かすためのエンジン | %LocalAppData%\Docker\wsl\data\ext4.vhdx |
| docker-desktop-data | イメージやコンテナを格納する | %LocalAppData%\Docker\wsl\distro\ext4.vhdx |

役割的にdocker-desktop-dataが容量圧迫の主犯なのでこれを容量の大きい所へ移送する。  	 

<br>

## 手順
### 1.Docker Desktop を止める
Docker Desktopはタスクトレイに常駐しているため、Dockerアイコンを右クリックして、"Quit Docker Desktop"をクリックする。  

<br>

### 2.wslのディストリビューションを止める
```
> wsl --shutdown
```
こちらで確認  
```
> wsl -l -v
  NAME                   STATE           VERSION
* Ubuntu                 Stopped         2
  docker-desktop-data    Stopped         2
  docker-desktop         Stopped         2
```

<br>

### 3.docker-desktop-dataをエクスポート
docker-desktop-dataを指定の場所にエクスポートする。
基本的なコマンドは↓  
`wsl --export <ディストリビューション名> <保存先>`

今回は「docker-desktop-data」を作業用に「D:\Docker」に格納する
```
wsl --export docker-desktop-data  D:\Docker\docker-desktop-data.tar
```

<br>

### 4.ディストリビューションの登録を一度解除する
エクスポートしたdocker-desktop-data再登録するため一度解除する  
```
> wsl --unregister docker-desktop-data
登録を解除しています...
``` 

再度確認
```
> wsl -l -v
  NAME              STATE           VERSION
* Ubuntu            Stopped         2
  docker-desktop    Stopped         2
```

<br>

### 5.エクスポートしたディストリビューションのインポートする
docker-desktop-data再登録する。  
この時、インストール場所は容量に余裕のある場所を指定する。  
再登録のコマンドは↓  
`wsl –import <ディストリビューション> <インストール場所> <ファイル名> [オプション]`  

今回は先ほどエクスポートした「D:\Docker\docker-desktop-data.tar」を「D:\Docker\wsl\data」へインポートする
```
> wsl --import docker-desktop-data D:\Docker\wsl\data D:\Docker\docker-desktop-data.tar
```
登録ができたか確認
```
> wsl -l -v
  NAME                   STATE           VERSION
* Ubuntu                 Stopped         2
  docker-desktop         Stopped         2
  docker-desktop-data    Stopped         2
```

<br>

参考：  
https://qiita.com/neko_the_shadow/items/ae87b2480345152bc3cb  

https://nosubject.io/windowsdocker-desktop-move-disk-image/　　
