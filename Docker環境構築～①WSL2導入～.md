# WSL2でUbuntu環境を構築する

## 環境について
Windows10 Pro 20H2  

<br>

### Windowsのバージョンの確認方法
Windows ロゴ キー + R キー を押して、「winver」を入力し、 [OK] を選択する  
  
<br><br>

## 手順  

1. Linux 用 Windows サブシステムを有効にする  
``` PowerShell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

<br>

2. 仮想マシンの機能を有効にする  
``` PowerShell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

<br>

3. 再起動 して WSL のインストールを完了し、WSL 2 に更新する。  

<br>

4. Linux カーネル更新プログラム パッケージをダウンロード＆インストール  
公式の「x64 マシン用 WSL2 Linux カーネル更新プログラム パッケージ」のリンク先をダウンロードして、インストール  
https://docs.microsoft.com/ja-jp/windows/wsl/install-win10  

<br>

5. WSL 2 を既定のバージョンとして設定する  
``` PowerShell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

<br>

6. Linux ディストリビューションをインストールする  
Microsoft Store を開き、希望する Linux ディストリビューションを選択する

<br>

7. 初回起動  
Ubuntuを起動するとユーザー、パスワードの設定を要求される。  

<br>

8. 諸々確認  
WSL2で実行されるのか確認する  
``` PowerShell
wsl -l -v
```

以上の設定が完了したら、環境構築は完了。

<br><br>

---
### 参考  
[Windows 10 用 Windows Subsystem for Linux のインストール ガイド　公式（一撃で解決）]  
https://docs.microsoft.com/ja-jp/windows/wsl/install-win10  

[Windows 10 Home で WSL 2 + Docker を使う]  
https://qiita.com/KoKeCross/items/a6365af2594a102a817b

--- 