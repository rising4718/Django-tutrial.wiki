
[公式ページ](https://docs.djangoproject.com/en/4.2/howto/windows/)
## ▶pythonがインストールされているか確認

```
py --version
```

## ▶作業フォルダに移動して仮想環境構築

・ディレクトリ作成
```
mkdir myblog
```
・ディレクトリ移動
```
cd myblog
```
・仮想環境構築
※python-blogの部分が任意のプロジェクト名
```
py -m venv python-blog
```

## 仮想環境をアクティベート
```
project-name\Scripts\activate.bat
```
例　python-blogという仮想環境をアクティベートするなら
```
python-blog\Scripts\activate.bat
```
無事アクティベート出来たら以下の表示に切り替わる
```
(python-blog) C:\Users\rise1\Desktop\dev>
```
## ▶仮想環境にDjangoをインストール
```
py -m pip install Django
```



