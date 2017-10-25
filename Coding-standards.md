## Coding Standards
このページでは tebkukuro プロジェクトにおけるコーディング規約をまとめています。
規約は必要に応じて随時追加していきます。

### Frontend

- ディレクトリ構成 
  - pages 直下には page ファイルのみ格納
  - page 以外のものは必ず directory を作成して配置 (e.g. containers/ )
  - Jest のテストは各ディレクトリの直下へ配置 (e.g. MyComponent/\__test__ )
    - page のテストは誤ってルーティングされることを防ぐため、テストのみ pageTests ディレクトリに格納


- JavaScript
#### `bind(this)`について 

this の bind が必要なケースは、アロー関数式を利用して bind を不要にする(不要な理由は[こちらの記事](https://qiita.com/mejileben/items/69e5facdb60781927929)を参照)。
これによりボイラープレートと、Flow による型チェックの対象を減らせるメリットがある。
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
constructor(){
  super(props)
}

onSubmitHandler: (e) => {
  this.onSubmit()
}
````

### Backend
