This page is a guide for creating a simple todo app with angular.

## Goal

I want you to get familiar with angular.

This repository hides difficulty to build a new app.

So after you'll finish this hands on, I recommend you to read official [tutorial](https://angular.io/tutorial) and [style guide](https://angular.io/guide/styleguide).

I hope you feel easier to read these docs than before.


## Not do

these are not do in this hands on.

1. How to build docker.
2. How to build rails api.
3. CSS styling.
4. How to write test in jasmine and protoractor.


## Prepare to practice

1. fork this repository.
2. clone your forked repository.
3. execute docker build script.   
  `$ ./script/docker-build.sh`
4. execute docker up script.   
  `$ ./script/docker-up.sh`

after you up docker containers, you can access these pages.

1. [api docs](http://localhost:3000/swagger-ui/dist/index.html)
2. [example app](http://localhost:3000/front-example/index.html)

## Open welcome page

To confirm your environment, access `http://localhost:4200` to open angular welcome page.

## Install bootstrap and font awesome(optional)

the example app use `bootstrap` and `font awesome` for style.

1. bootstrap

official page is [here](https://ng-bootstrap.github.io/#/getting-started).

run these commands.

```
$ docker exec -it todo ash
$ npm install --save @ng-bootstrap/ng-bootstrap
```

then, add `NgbModule.forRoot()` to your `app.module.ts`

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

if your file will not add import automatically, add this line at the top of the file.

```
import { NgbModule } from '@ng-bootstrap/ng-bootstrap';
```


next, add bootstrapCDN's link tag in your `index.html`.

link tag is `<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">`

```
<head>
  ...
   <!-- bootstrap -->
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
  ...
</head>
```

now, bootstrap is ready.

2. font awesome

official page is [here](https://fontawesome.com/get-started)

add script tag to your `index.html`.

script tag is `<script defer src="https://use.fontawesome.com/releases/v5.0.9/js/all.js" integrity="sha384-8iPTk2s/jMVj81dnzb/iFR2sdA7u06vHJyyLlAd4snFpCl/SnyUjRrbdJsw1pGIl" crossorigin="anonymous"></script>`

```
<head>
...
  <!-- font awesome -->
  <script defer src="https://use.fontawesome.com/releases/v5.0.9/js/all.js" integrity="sha384-8iPTk2s/jMVj81dnzb/iFR2sdA7u06vHJyyLlAd4snFpCl/SnyUjRrbdJsw1pGIl" crossorigin="anonymous"></script>
...
</head>
```

now, font awesome is ready.


## Add todo model

add todo model in `src/app/todo.ts`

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

## Add todo service

add todo service in `src/app/todo.service.ts`

this service has only `get` and `update` .

when you need other methods, you can add new methods with reference to `get` and `update` .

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

add todo service and http module to `app.module.ts`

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

after add these lines, confirm import.
if no import statement, add import at the top of the file.

```
import { HttpClientModule } from '@angular/common/http';
import { TodoService } from './todo.service';
```

## Create todos component

create your first component.

```
$ docker exec -it todo ash
$ node_modules/.bin/ng generate component todos
```

## Show todos component

modify `src/app/app.component.html`

```
<app-todos></app-todos>
```

after you save, browser will change to `todos works!`

## Get all Todos

call `getTodos` in todos component.

inject todo service in `todos.component.ts` .

```
constructor(
  private todoService: TodoService,
) {}
```

while you are typing, you should use code completion to auto import.

if your file will not add import automatically, add this line at the top of the file.

```
import { TodoService } from '../todo.service';
```

then, declare todos property to store the result of call get api.

```
export class TodosComponent implements OnInit {
  todos: Todo[] = [];
  ...
}
```

if your file will not add import automatically, add this line at the top of the file.

```
import { Todo } from '../todo';
```

next, add a method to call service method.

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

finally, call this method on init.

```
  ngOnInit() {
    this.getTodos();
  }
```

`ngOnInit` is one of the life cycle hooks.

if you are interested in life cycle hooks, check [here](https://angular.io/guide/lifecycle-hooks).

after you save, this app calls get api when todos component has prepared.

## List todos

modify `todos.component.html`

```
<p>Todo List</p>

<ng-container *ngFor="let todo of todos">
  <p>name: {{todo.name}}</p>
</ng-container>
```

`ng-container` is angular's special tag.

this tag do nothing.

detail info is [here](https://angular.io/guide/structural-directives).

`ngFor` is one of structural directives.

structural directives' information is [here](https://angular.io/guide/structural-directives).

`{{}}` is a [template syntax](https://angular.io/guide/template-syntax).

you can write typescript here.

## Update Todo

before you use input tag, add `FormsModule` to `app.module.ts`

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

add import at the top of the file.

```
import { FormsModule } from '@angular/forms';
```

add a new method to `todos.component.ts`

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

next, modify `todos.component.html`

```
<p>Todo List</p>

<ng-container *ngFor="let todo of todos">
  <div>
    <input [(ngModel)]="todo.name">
    <button type="button" class="btn btn-primary add" (click)="saveTodo(todo)">save</button>
  </div>
</ng-container>
```

`[(ngModel)]` is 2 way binding.
detail info is [here](https://angular.io/guide/forms).

`(click)` is a template syntax.

info is [here](https://angular.io/guide/template-syntax).


## Modify free

now, you can get all todos and update a todo.

you can add features below at the same way.

you can refer to example app how to implement these features.

- create/delete todos
- done/undone todos
- star/unstar todos


## Before you finish

before you finish practicing, down docker.

```
$ ./script/docker-down.sh
```

## Reference

- [angular](https://angular.io/docs)
- [bootstrap](https://getbootstrap.com/docs/4.0/getting-started/introduction/)
- [font awesome](https://fontawesome.com/icons?d=gallery)
- [ng-bootstrap](https://ng-bootstrap.github.io/#/getting-started)
