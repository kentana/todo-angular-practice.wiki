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

angularのwelcomeページが出ればOKです。

## bootstrapとfont awesomeのインストール(任意)

実装例では、デザインの調整に `bootstrap` と `font awesome` を使用しています。

1. bootstrap

公式ページは[ここ](https://ng-bootstrap.github.io/#/getting-started)です。

下記のコマンドを実行してください。

```
$ docker exec -it todo ash
$ npm install --save @ng-bootstrap/ng-bootstrap
```

実行が完了したら、 `app.module.ts` に `NgbModule.forRoot()` を足してください。

```
@NgModule({
...
imports: [
  ...
  NgbModule.forRoot(),
  ...
],
...
})
```

`NgbModule` は手打ちすることをお勧めします。

コード補完から選択すれば、自動でimport文が追加されるはずです。

自動で追加されない場合は、以下の行をファイルの先頭に追加してください。

```
import { NgbModule } from '@ng-bootstrap/ng-bootstrap';
```

次に、bootstrapCDNのリンクを `index.html` に追加します。

linkタグの内容は、 `<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">` です。

```
<head>
  ...
   <!-- bootstrap -->
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
  ...
</head>
```

これでbootstrapの準備は完了です。

2. font awesome

公式ページは[ここ](https://fontawesome.com/get-started)です。

scriptタグを `index.html` に追加します。

scriptタグの内容は、 `<script defer src="https://use.fontawesome.com/releases/v5.0.9/js/all.js" integrity="sha384-8iPTk2s/jMVj81dnzb/iFR2sdA7u06vHJyyLlAd4snFpCl/SnyUjRrbdJsw1pGIl" crossorigin="anonymous"></script>` です。

```
<head>
...
  <!-- font awesome -->
  <script defer src="https://use.fontawesome.com/releases/v5.0.9/js/all.js" integrity="sha384-8iPTk2s/jMVj81dnzb/iFR2sdA7u06vHJyyLlAd4snFpCl/SnyUjRrbdJsw1pGIl" crossorigin="anonymous"></script>
...
</head>
```

これでfont awesomeの準備は完了です。


## todoモデルの追加

`src/app/todo.ts` にtodoモデルを追加します。

```
export class Todo {
  id?: number;
  name?: string;
  memo?: string;
  star?: boolean;
  done?: boolean;

  constructor() {
    this.name = '';
    this.star = false;
    this.done = false;
  }
}
```

## todoサービスの追加

todoサービスを `src/app/todo.service.ts` に追加します。

このサービスは、 `get` メソッドと `update` メソッドのみを実装してあります。

他のメソッドが必要になったら、 `get` と `update` を参考にして実装してみてください。

```
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';

import { Observable } from 'rxjs/Observable';
import { of } from 'rxjs/observable/of';
import { catchError, map, tap } from 'rxjs/operators';

import { Todo } from './todo';

const httpOptions = {
  headers: new HttpHeaders({ 'Content-Type': 'application/json' })
};

@Injectable()
export class TodoService {

  private todosUrl = 'http://localhost:3000/todos';

  constructor(
    private http: HttpClient,
  ) { }

  // get todos.
  getTodoes(): Observable<Todo[]> {
    return this.http.get<Todo[]>(this.todosUrl)
      .pipe(
        tap(res => this.log(`fetched todos`)),
        catchError(this.handleError('getTodoes', []))
      );
  }

  // update todo.
  updateTodo(todo: Todo): Observable<any> {
    const url = `${this.todosUrl}/${todo.id}`;
    return this.http.put(url, todo, httpOptions).pipe(
      tap(res => this.log(`updated todo`)),
      catchError(this.handleError<any>('updateTodo'))
    );
  }

  /**
   * common error handler.
   * @param operation - failed operation name.
   * @param result - return value.
   */
  private handleError<T>(operation = 'operation', result?: T) {
    return (error: any): Observable<T> => {

      // TODO: better error handle.
      alert(`${operation} failed: ${error.message}`);
      return of(result as T);
    };
  }

  // write log.
  private log(message: string) {
    console.log('TodoService: ' + message);
  }
}
```

`app.module.ts` にtodo serviceとhttpモジュールを追加します。

```
...
imports: [
    BrowserModule,
    NgbModule.forRoot(),
    HttpClientModule,
],
...
providers: [
  TodoService,
],
```

上記の行を足したら、import文を確認してください。
追加されなかった場合は、ファイル上部に以下を足してください。

```
import { HttpClientModule } from '@angular/common/http';
import { TodoService } from './todo.service';
```


## todosコンポーネント作成

todosコンポーネントを作成します。

以下のコマンドを実行してください。

```
$ docker exec -it todo ash
$ node_modules/.bin/ng generate component todos
```

## todosコンポーネントを表示

`src/app/app.component.html` を修正してください。

```
<app-todos></app-todos>
```

保存すると、ブラウザの表示が、 `todos works!` になるはずです。

## 全てのtodoを取得

todosコンポーネントで `getTodos` を呼び出します。

`todos.component.ts` に、todoサービスをDIします。

```
constructor(
  private todoService: TodoService,
) {}
```

TodoServiceのimportを確認してください。
追加されていなければ、以下をファイル上部に足してください。

```
import { TodoService } from '../todo.service';
```

get APIのレスポンスを格納するため、todosプロパティを宣言します。

```
export class TodosComponent implements OnInit {
  todos: Todo[] = [];
  ...
}
```

import文が追加されなかった場合は、以下を追加してください。

```
import { Todo } from '../todo';
```

次に、サービスのメソッドを呼ぶメソッドを足します。

```
ngOnInit() {
  }

  /**
   * get todos from api.
   * @returns void
   */
  getTodos(): void {
    this.todoService.getTodoes()
      .subscribe(todos => this.todos = todos);
  }
```

最後に、initの中で、上記のメソッドを呼びます。

```
  ngOnInit() {
    this.getTodos();
  }
```

`ngOnInit` はライフサイクルフックのメンバーです。

ライフサイクルフックの情報は、 [ここ](https://angular.io/guide/lifecycle-hooks)を参照してください。

保存すると、todoコンポーネントの描画完了後に、getのAPIを呼ぶようになります。

## todoを表示

`todos.component.html` を修正します。

```
<p>Todo List</p>

<ng-container *ngFor="let todo of todos">
  <p>name: {{todo.name}}</p>
</ng-container>
```

`ng-container` はangularの特別なタグです。

このタグはHTMLに影響を与えません。
詳細は[ここ](https://angular.io/guide/structural-directives)です。

`ngFor` はテンプレート内でのループ処理を行うために使用します。
詳細は[ここ](https://angular.io/guide/structural-directives)です。

`{{}}` は中にtypescriptを書くことができます。
詳細は[ここ](https://angular.io/guide/template-syntax)です。


## todoを更新する

inputタグを使用する前に、 `app.module.ts` に `FormsModule` を追加します。

```
...
  imports: [
    NgbModule.forRoot(),
    BrowserModule,
    HttpClientModule,
    FormsModule,
  ],
...
```

import文も追加します。

```
import { FormsModule } from '@angular/forms';
```

`todos.component.ts` に新しいメソッドを追加します。

```
 /**
  * save todo.
  */
  saveTodo(todo: Todo) {
    this.todoService.updateTodo(todo).subscribe((res) => {
      this.getTodos();
    });
  }
```

`todos.component.html` を修正します。

```
<p>Todo List</p>

<ng-container *ngFor="let todo of todos">
  <div>
    <input [(ngModel)]="todo.name">
    <button type="button" class="btn btn-primary add" (click)="saveTodo(todo)">save</button>
  </div>
</ng-container>
```

`[(ngModel)]` は2wayバインディングです。詳細は[ここ](https://angular.io/guide/forms)です。

`(click)` はテンプレートシンタックスです。詳細は[ここ](https://angular.io/guide/template-syntax)です。


## 自由に改造する

ここまでで、全てのtodoを取得する処理と指定したtodoを更新する処理を追加しました。

同じ要領で以下の機能を足すことができます。

これらの機能は実装例に実装されていますので、適宜実装例を参照してみてください。

- todoの追加/削除
- todoを完了にする/未完了にする
- todoにスターをつける/とる

## チュートリアルを終える前に

チュートリアルを終える前に、以下のコマンドでdockerを終了してください。

```
$ ./script/docker-down.sh
```

## 参考URL

- [angular](https://angular.io/docs)
- [bootstrap](https://getbootstrap.com/docs/4.0/getting-started/introduction/)
- [font awesome](https://fontawesome.com/icons?d=gallery)
- [ng-bootstrap](https://ng-bootstrap.github.io/#/getting-started)
