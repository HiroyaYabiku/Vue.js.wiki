# 【ディレクティブとは】
<br>

<img width="608" alt="2018-11-27 21 37 55" src="https://user-images.githubusercontent.com/17002094/49082279-bae96000-f28c-11e8-81be-4c7f165bcb8e.png">

代表的なディレクティブが下記となっています。

<img width="589" alt="2018-11-27 21 39 54" src="https://user-images.githubusercontent.com/17002094/49082399-026fec00-f28d-11e8-840f-fb0761d44757.png">

### ディレクティブ一覧
[https://012-jp.vuejs.org/api/directives.html](https://012-jp.vuejs.org/api/directives.html)

<br>
<br>

## ■ v-bindについて
v-bindディレクティブを使うことで、UIにdataオプションをバインド（結びつける）することができます。

<img width="614" alt="2018-11-28 21 27 41" src="https://user-images.githubusercontent.com/17002094/49151861-77f2bf80-f354-11e8-809e-047aa04edeb7.png">

<br>
<br>

## ■ v-ifについて

条件分岐v-ifを利用することで、**要素の表示 / 非表示を切り替える**ことができます。

<img width="610" alt="2018-11-28 21 37 29" src="https://user-images.githubusercontent.com/17002094/49152348-dbc9b800-f355-11e8-9ba5-6e6eb6bb2ff0.png">

v-ifを使用した場合、非表示の時はDOMレベルで削除されます。<br>
要素を頻繁に表示 / 非表示を繰り返す場合、描画コストが高くなる恐れがあるので注意が必要。

対策としては、cssのdiplayプロパティを利用して表示 / 非表示を切り替える**v-showディレクティブ**を使用する。