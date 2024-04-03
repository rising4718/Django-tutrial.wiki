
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

## 一連のコマンド
```
C:\Users\rise1\Desktop\dev>py -m venv python-blog

C:\Users\rise1\Desktop\dev>python-blog\Scripts\activate.bat

(python-blog) C:\Users\rise1\Desktop\dev>py -m pip install Django
Collecting Django
  Using cached Django-5.0.3-py3-none-any.whl.metadata (4.2 kB)
Collecting asgiref<4,>=3.7.0 (from Django)
  Using cached asgiref-3.8.1-py3-none-any.whl.metadata (9.3 kB)
Collecting sqlparse>=0.3.1 (from Django)
  Using cached sqlparse-0.4.4-py3-none-any.whl.metadata (4.0 kB)
Collecting tzdata (from Django)
  Using cached tzdata-2024.1-py2.py3-none-any.whl.metadata (1.4 kB)
Using cached Django-5.0.3-py3-none-any.whl (8.2 MB)
Using cached asgiref-3.8.1-py3-none-any.whl (23 kB)
Using cached sqlparse-0.4.4-py3-none-any.whl (41 kB)
Using cached tzdata-2024.1-py2.py3-none-any.whl (345 kB)
Installing collected packages: tzdata, sqlparse, asgiref, Django
Successfully installed Django-5.0.3 asgiref-3.8.1 sqlparse-0.4.4 tzdata-2024.1

(python-blog) C:\Users\rise1\Desktop\dev>django-admin

Type 'django-admin help <subcommand>' for help on a specific subcommand.

Available subcommands:

[django]
    check
    compilemessages
    createcachetable
    dbshell
    diffsettings
    dumpdata
    flush
    inspectdb
    loaddata
    makemessages
    makemigrations
    migrate
    optimizemigration
    runserver
    sendtestemail
    shell
    showmigrations
    sqlflush
    sqlmigrate
    sqlsequencereset
    squashmigrations
    startapp
    startproject
    test
    testserver
Note that only Django core commands are listed as settings are not properly configured (error: Requested setting INSTALLED_APPS, but settings are not configured. You must either define the environment variable DJANGO_SETTINGS_MODULE or call settings.configure() before accessing settings.).
```



