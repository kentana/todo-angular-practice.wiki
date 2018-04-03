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

1. [APIドキュメント](http://localhost:3000/swagger-ui/dist/index.html)
2. [実装例](http://localhost:3000/front-example/index.html)

## スタートページを開ける

開発環境の構築に問題がないか確認するため、 `http://localhost:4200` にアクセスしてください。

angularのwelcomeページが出れば大丈夫です。

## bootstrapとfont awesomeのインストール(任意)

実装例では、デザインの調整に `bootstrap` と `font awesome` を使用しています。

1. bootstrap

公式ページは[ここ](https://ng-bootstrap.github.io/#/getting-started)です。

下記のコマンドを実行してください。

```
$ docker exec -it todo ash
$ npm install --save @ng-bootstrap/ng-bootstrap
```