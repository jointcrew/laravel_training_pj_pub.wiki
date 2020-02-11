Welcome to the laravel_training_pj_pub wiki!
1. GitHubの[install](https://git-scm.com/downloads)
   * 初期設定　[参考](https://qiita.com/taketakekaho/items/75161e1273dca98cb4e1)
   * [Gitコマンド](https://howpon.com/3663)を使えるようにする
   * [branch](e5520453f92dcd4274f1)の作成
   * [Git](https://git-scm.com/about)

2. DBへの接続設定
   * GCPへログインしSQLメニューの接続タブへグローバスIPアドレスの登録を行う
     ![GCP-接続](https://user-images.githubusercontent.com/60183320/74212415-70a89f00-4cd7-11ea-8935-912ac3b1db63.PNG)
3. Google SDK
   * [install](https://cloud.google.com/sdk/docs?hl=ja)
   * Project : jc-test-pj001
   * TimeZone : asia-northeast1-a
   * コマンド<br>
     --認証情報がローカルに保存されているか確認<br>
       gcloud auth list<br>
     --有効なSDK構成のプロパティリストの表示<br>
       gcloud config list<br>
     --現在のCloud SDKインストールと有効なSDK構成に関する情報<br>
       gcloud info<br>
     --ヘルプ<br>
       gcloud help<br>
     --アプリケーションのデプロイ<br>
       gcloud app deploy<br>

