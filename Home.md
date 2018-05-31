## これは何

Django REST FrameworkのテストAPI．

## 開発環境

macOS 10.13.4で確認．

- Python 3.6 or later
- pipenv
- Django 2.0.5
- djangorestframework 3.8.5

### Setup environment

pipenvをインストールする．

```bash
$ python -V
Python 3.6.0
$ pip install --upgrade pip
$ pip install pipenv
```

リポジトリをローカルにクローン

```bash
$ git clone https://github.com/StudioAquatan/django_sample_api
$ cd django_sample_api
```

仮想環境のセットアップ．pyenvをインストール済みの場合，指定されるpythonのバージョンが未インストールでも，自動でインストールするか聞いてくれる．

```bash
$ env PIPENV_VENV_IN_PROJECT=1 pipenv install
```

データベースのセットアップ

```bash
$ cd src
$ pipenv run python manage.py migrate
$ pipenv run python manage.py createsuperuser
```


