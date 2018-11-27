## ■ Vue.jsを使う3パターン
![vue js](https://user-images.githubusercontent.com/17002094/48978657-1fbc8300-f0f2-11e8-94c1-8d99b849483d.jpg)

<br>

## ■ Vue.jsを試すには、JSFiddle が最も簡単
[https://jsfiddle.net/](https://jsfiddle.net/)

JSFiddleはアカウントを作成しなくても使用することができますが、**便利な設定を行う為には無料でアカウントを作成**する必要があります。

JSFiddleの使い方・便利な設定<br>
<pre>
・ Auto-run code　→　Runを押さなくても自動でプログラムが実行される<br>
・ clear-console on run　→　Runが実行される度にコンソールをクリアする
</pre>

<br>
<br>

## ■ Vue.jsをCDNから読み込もう
### Vue.js org
https://jp.vuejs.org/v2/guide/installation.html#ad

<br>
<br>

## ■ Vueインスタンス
インスタンスとは、クラス（設計図）を実体化すること。オブジェクト志向のプログラミング言語で使います。

<pre>
var vm = new Vue({
  // options
  オプション名: 値 　←　左記のようにハッシュ形式で指定
})
</pre>
Vue関数に『オプション』を渡して、インスタンス化（実体化）することで、Vue.jsを実行することができます。

<br>

### 『el』オプションにマウントする要素を指定し、『data』を表示する
<pre>
var vm = new Vue({
  // options
  el: '#app',
  data: {
    message: 'Hello Vue.js!'
    プロパティ名: 値
  }
})
</pre>
<br>
※ Vue.jsのオプション一覧<br>

[https://012-jp.vuejs.org/api/options.html](https://012-jp.vuejs.org/api/options.html)

<br>
<br>


## ■ データバインディングについて
簡単に言うと、データと描画を同期する仕組みで、先ほど『message』プロパティを表示したのもデータバインディングの例となります。<br>

![vue_pra02](https://user-images.githubusercontent.com/17002094/49080939-9a1f0b80-f288-11e8-96a9-17c6ebcee656.jpg)

### データバインディングの種類
<pre>
・ 単方向バインティング（One Way）<br>
・ 双方向バインティング（Two Way）<br>
・ ワンタイムバインティング（One Time）
</pre>

<br>
<br>

## ■ Mustache構文（マスタッシュ）
『message』プロパティを二重の中カッコで囲みましたが、このような構文を**マスタッシュ構文**といいます。
<pre>
{{  }}
</pre>
<br>

<img width="631" alt="2018-11-27 21 25 24" src="https://user-images.githubusercontent.com/17002094/49081700-faaf4800-f28a-11e8-984b-4640f43c9f2e.png">

<br>
<br>

## ■ dataオプションにオブジェクトや配列を設定してみよう
<pre>
var vm = new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue.js!',
    count: 0,
    user: {
      lastName: 'Yamada',
      firstName: 'Taro',
      prefecture: 'Tokyo',
    },
    colors: ['Red', 'Green', 'Blue']
  }
})
</pre>

<br>
<br>

## ■ ディレクティブとは

<img width="608" alt="2018-11-27 21 37 55" src="https://user-images.githubusercontent.com/17002094/49082279-bae96000-f28c-11e8-81be-4c7f165bcb8e.png">

代表的なディレクティブが下記となっています。

<img width="589" alt="2018-11-27 21 39 54" src="https://user-images.githubusercontent.com/17002094/49082399-026fec00-f28d-11e8-840f-fb0761d44757.png">

### ディレクティブ一覧
[https://012-jp.vuejs.org/api/directives.html](https://012-jp.vuejs.org/api/directives.html)
