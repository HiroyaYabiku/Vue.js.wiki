<br>

## ■ コンポーネントの基本
### コンポーネントとは

* ページを構成するUI部品
* テンプレートとそのロジックから構成
* よく使う機能をコンポーネント化<br>
→ 再利用性が高くなる<br>
→ コードの見通しがよくなる<br>

コンポーネントを使用することで開発効率を上げることができます。

<br>

### 【Vue.componentメソッドの作り方】
```
Vue.component(コンポーネントの名前, コンポーネントの定義情報)
```
<br>

<hr>

【例題】
* Hello! と表示するUIパーツを作成
* ページ内で、使い回しできるようにしたい

<hr>

<br>

### 【 js 】
```
Vue.component('hello-component', {
  template: '<p>Hello !</p>'
});

var vm = new Vue({
  el: '#app',  
})

※　『 Vue.component 』 を Vueインスタンスより前に記述するのがポイント
```

<br>

### 【 html 】
```
<div id="app">
  <hello-component></hello-component>
</div>
```

