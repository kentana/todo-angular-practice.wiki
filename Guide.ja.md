このページは、簡単なangularアプリを作成するためのチュートリアルです。

## 目的

このチュートリアルを通して、angularに少しでも慣れてもらうことを目的としています。

難しいことを極力隠して実装しているので、このチュートリアルをやった後に、公式の[チュートリアル](https://angular.io/tutorial)や[スタイルガイド](https://angular.io/guide/styleguide)を読むことをお勧めします。

## やらないこと

このチュートリアルでは、以下のことは扱いません。

1. docker環境の構築方法
2. Rails APIの作成方法
3. CSSによるスタイル
4. jasmineやprotoractorを使用したテスト

## 準備

1. リポジトリをforkする
2. forkしたリポジトリをクローンする
3. dockerのビルドスクリプトを実行する
  `$ ./script/docker-build.sh`
4. dockerの起動スクリプトを実行する
  `$ ./script/docker-up.sh`

dockerコンテナ実行後、以下のページにアクセスできます。

1. [APIドキュメント]()
2. 