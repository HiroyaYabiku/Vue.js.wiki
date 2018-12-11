<br>

## ■ v-forについて
**v-forディレクティブ**を使用することで、**配列あるいはオブジェクト**のリストデータをレンダリング（繰り返しレンダリング）することができます。

v-forディレクティブの属性値は ```バリュー in 配列（オブジェクト）``` というJavascript式ではない特別な構文が使われます。

**バリュー**は反復されている配列の**それぞれの要素に参照できる変数**です。

特別な構文ですが、直感的に理解できるかと思います。

<br>

<img width="615" alt="2018-12-09 13 50 07" src="https://user-images.githubusercontent.com/17002094/49693555-682b7480-fbb9-11e8-9782-7ecc9116c332.png">

<br>
<br>

### ■ 配列・オブジェクトの記述例

<br>

**配列**とは、『連番が付けられた変数の集合体』のこと<br>
<br>
例）
<br>
```
colors: ['Red', 'Green', 'yellow']
```

<hr>


**オブジェクト**とは、キーに関連付けてデータを格納するデータ構造<br>
<br>
例）
<br>
```
user: {
  firstName: 'Taro',
  lastName: 'Yamada',
  age: 30
}
```
<br>

<hr>

### 【 html 】
```
<div id="app">
  <ol>
    <li v-for="color in colors">{{ color }}</li>
  </ol>
  <hr>
  <ul>
    <li v-for="(value, key) in user">
      {{ key }} : {{ value }}
    </li>
  </ul>
</div>
```

### 【 js 】
```
var vm = new Vue({
  el: '#app',
  data: {
    colors: ['Red', 'Green', 'yellow'],
    user: {
      firstName: 'Taro',
      lastName: 'Yamada',
      age: 30
    }
  }
})
```

<br>

## ■ v-onについて
v-on ディレクティブを使うことで、イベント発火時の JavaScript の実行が可能になります。

<img width="630" alt="2018-12-11 21 34 41" src="https://user-images.githubusercontent.com/17002094/49801102-98773c80-fd8c-11e8-878f-6c9f66e541fe.png">

<br>

<hr>

<br>

v-on ディレクティブを使い、**ボタンをクリックしたら現在時刻を表示するプログラム**を書いてみましょう。

### 【 html 】
```
<div id="app">
  <button v-on:click="onclick">
    Click !
  </button>
  <p>
  {{ now }}
  </p>
</div>
```

### 【 js 】
```
var vm = new Vue({
  el: '#app',
  data: {
    now: ''
  },
  methods: {
    onclick: function() {
    this.now = new Date().toLocaleString();
    }
  }
})
```

<br>

## ■ v-modelについて

v-model ディレクティブを使用することで、form の input 要素 や textarea 要素、 select 要素に**双方向 (two-way) データバインディング**を作成することができ、Vue.jsの醍醐味の一つでもあります。

<br>

例題：
input 要素に、Vueインスタンスのmessageプロパティをデータバインディングしてみましょう。

　<hr>

### 【 html 】
```
<div id="app">
  <p>
    <input type="text" v-model="message">    
  </p>
  {{ $data }}
</div>
```

### 【 js 】
```
var vm = new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue.js'
  }
})
```
