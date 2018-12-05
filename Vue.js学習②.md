# 【ディレクティブ】
<br>

<img width="608" alt="2018-11-27 21 37 55" src="https://user-images.githubusercontent.com/17002094/49082279-bae96000-f28c-11e8-81be-4c7f165bcb8e.png">

代表的なディレクティブが下記となっています。

<img width="589" alt="2018-11-27 21 39 54" src="https://user-images.githubusercontent.com/17002094/49082399-026fec00-f28d-11e8-840f-fb0761d44757.png">

### ディレクティブ一覧
[https://012-jp.vuejs.org/api/directives.html](https://012-jp.vuejs.org/api/directives.html)

<br>
<br>

## ■ v-bindについて
v-bindディレクティブを使うことで、UIにdataオプションを**バインド**（結びつける）することができます。

<img width="614" alt="2018-11-28 21 27 41" src="https://user-images.githubusercontent.com/17002094/49151861-77f2bf80-f354-11e8-809e-047aa04edeb7.png">


### 【 html 】
```
<div id="app">
  <input type="text" v-bind:value="message">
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

<br>
<br>

## ■ v-ifについて

条件分岐v-ifを利用することで、**要素の表示 / 非表示を切り替える**ことができます。

<img width="610" alt="2018-11-28 21 37 29" src="https://user-images.githubusercontent.com/17002094/49152348-dbc9b800-f355-11e8-9ba5-6e6eb6bb2ff0.png">

v-ifを使用した場合、非表示の時は**DOMレベルで削除**されます。<br>
要素を頻繁に表示 / 非表示を繰り返す場合、**描画コストが高くなる恐れがある**ので注意が必要。

### 【 html 】
```
<div id="app">
  <div v-if="show">表示</div>
  <div v-if="hide">非表示</div>
</div>
```

### 【 js 】
```
var vm = new Vue({
  el: '#app',
  data: {
    show: true,
    hide: false
  }
})
```

```
<button @click="show = !show">ボタン</button>
```
↑上記を書くことで簡単に表示 / 非表示を切り替えることができる。

<br>
<br>

## ■ v-showについて

条件分岐v-showは、DOMから要素を削除するのではなく、**cssのdisplayプロパティ**を on/off することで表示 / 非表示を切り替えます。

<img width="596" alt="2018-12-03 21 03 42" src="https://user-images.githubusercontent.com/17002094/49372725-f37eb300-f73e-11e8-83db-86afdd211f98.png">

### 【 html 】
```
<div id="app">
  <div v-show="show">表示</div>
  <div v-show="hide">非表示</div>
</div>
```

### 【 js 】
```
var vm = new Vue({
  el: '#app',
  data: {
    show: true,
    hide: false
  }
})
```

