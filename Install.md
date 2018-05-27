## インストール

fesはGoogleAppEngineで動作するWebCMSです。
まずGCPのSDKをインストールしてある前提です。

https://github.com/secondarykey/fes

からダウンロード（git,go getでも可）した後、
appディレクトリにパスを移動します。コンソールを立ち上げ、

開発サーバは

> dev_appserver.yaml app.yaml

デプロイは

> gcloud app deploy --project={projectid} --version={versionname} app.yaml

で行います。
vendoring やってないのだけど、いろいろ試行錯誤中で、まだデプロイ方法が不確定。