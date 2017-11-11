## Coding Standards
このページでは tebkukuro プロジェクトにおけるコーディング規約をまとめています。
規約は必要に応じて随時追加していきます。

### Frontend

#### ディレクトリ構成 
- pages ディレクトリには page ファイルのみ格納
- container、actionなど、page 以外のものは必ず別に directory を作成して配置 (e.g. containers/ )
- Jest のテストは各ディレクトリの直下へ配置 (e.g. MyComponent/\_\_test\_\_ )
  - page のテストは誤ってルーティングされることを防ぐため、 pageTests ディレクトリに格納


#### JavaScript
- `bind(this)`について 

関数・メソッドにおいて、this の bind が必要となった場合は、アロー関数式を利用して bind の使用を避ける(アロー関数で bind が不要な理由は[こちらの記事](https://qiita.com/mejileben/items/69e5facdb60781927929)を参照)。
bind の使用を避けることで、ボイラープレートとFlow による型チェックの対象を減らせるメリットがある。
例えば、React コンポーネントにおける以下のコードは、
````
constructor(props){
  super(props)
  this.onSubmitHandler = this.onSubmitHandler.bind(this)
}

onSubmitHandler(e){
  this.onSubmit()
}
````

下記のように記述すること。

````
constructor(props){
  super(props)
}

onSubmitHandler = (e) => {
  this.onSubmit()
}
````

### Backend
