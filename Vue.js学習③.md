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

