**# AWSでpython3.6.4+Django**

# 1.インストールについて。

前提条件は以下のとおり

想定環境

mac バージョン9以上
Python 3.6
Django 2.0.3
Elastic Beanstalk 3.12.4


AWS
EC2 AmazonLinux


・Python 3.6
・Django 2.0.3
上記二つのインストール方法は割愛いたします。

次にAWSを使うのに便利なElastic Beanstalkをインストール

基本的にはAWS公式サイトのとおりやれば問題ないです。

`$ pip3 install awsebcli --upgrade --user`


python3.6系をメインに使う場合(なくても大丈夫)
PATH 変数に実行可能パス ~/Library/Python/3.4/bin を追加します。

使っているShellに以下を追記。

export PATH=[LOCAL_PATH]:$PATH
_Ex.export PATH=~/Library/Python/3.4/bin:$PATH_

以下で有効化
`$ source ~/[PROFILE_SCRIPT]`
_Ex source ~/.profile_

`$ eb --version`

正常にインストールできていれば以下の文言が表示されます。

_EB CLI 3.7.8 (Python *.*.*)_

_Ex. EB CLI 3.7.8 (Python 3.4.1_)

※Install状況によってはPython 2.7系の表示になってしまいますが
  実際にサーバーサイドでPython動かすときは別途指定なので問題ないです。
  アップロードやサーバ構築に使ってる模様。


参考:https://docs.aws.amazon.com/ja_jp/elasticbeanstalk/latest/dg/eb-cli3-install-osx.html
(AWS 公式サイト)

## 1-1下準備
  DjangoでSampleのサイトを作成しておく。
  作成したプロジェクトのカレントディレクトリで以下コマンドを実行
`$ pip freeze > requirements.txt`
`$ mkdir .ebextensions`
`$ vi .ebextensions/django.config`

_  option_settings:_
  _aws:elasticbeanstalk:container:python:_
    _WSGIPath: [projectName]/wsgi.py_

  上記を書き込み保存。
  (_Ex.WSGIPath: nsmLogin/wsgi.py_)基本的にはカレントディレクトリネームになると思われます。

  
  
参考:https://docs.aws.amazon.com/ja_jp/elasticbeanstalk/latest/dg/create-deploy-python-django.html#python-django-setup-venv

# 2.EB環境構築

1-1で作成したプロジェクトのカレントディレクトリで以下コマンドを実行

・まず大きな箱ともいえるアプリケーションの登録をします。
  (できた物はAWSのサイトのElastic Beanstalkで確認できます

`$ eb init -p python-Ver [App name]`

(default is 3): 9

Application nsmSample20180611 has been created.

・次に初期設定を行います。
1-1で作成したプロジェクトのカレントディレクトリで以下コマンドを実行

`$eb init`

...

Enter passphrase (empty for no passphrase): (なにも入力しないでエンター)

Enter same passphrase again: (なにも入力しないでエンター)

...

`$ eb create nsmSample20180611`

これで10分ほど待つとサーバーが構築されます。
Elastic Beanstalkで作製すると 
~/Users/username/.ssh配下にkeyが作成されるので、どっかにコピーしてsshとかで使う

インスタンスを選択して接続を選ぶと、以下のような文言がでるのでそれをそのまま貼り付けてssh接続可能

_Ex. ssh -i "nsmSample20180611" ec2-user@ec2-13-230-231-199.ap-northeast-1.compute.amazonaws.com_

# 3.サーバにデプロイ

・環境のドメイン名を見つけます。
`$ eb status`
1-1で作成したプロジェクトのカレントディレクトリで以下コマンドを実行

`$ eb status`

  ...

  CNAME: nsmSample20180611.chfjsrhpj2.ap-northeast-1.elasticbeanstalk.com

  ...

(上記のURLをsetting.pyのALLOWED_HOSTSに入れる。)

ALLOWED_HOSTS = ['nsmSample20180611.chfjsrhpj2.ap-northeast-1.elasticbeanstalk.com']

・アプリケーションをデプロイします。
`$ eb deploy`

・以下コマンドでアプリケーションをブラウザで開いてくれます
`$eb open`
