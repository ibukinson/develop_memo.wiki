## DIについて
[猿でも分かる! Dependency Injection: 依存性の注入](https://qiita.com/hshimo/items/1136087e1c6e5c5b0d9f)  

依存性の高い車の場合
車が以下のパーツできている

ホンダのエンジン
ブリジストンのホイール
パナソニックのバッテリー
しかし、全部のパーツが半田ゴテでくっつけちゃってあるので、他のメーカーのバッテリーに変更ができない!

テストの視点から例えると、バッテリーだけの消耗テストがしたい場合

バッテリーだけ取り出して放電、充電の繰り返しテストができない
配線も半田ゴテでくっつけちゃっているので、車のランプをつけたり、エンジンをつけて放電・充電をしなくてはいけない!
つまり、全体としてしかテストできない!!

依存性の低い車の場合
パーツをどのようにもカスタマイズできる車
他社のバッテリーを入れる(注入する)ことができる

コードで説明
以下が、依存性の高い、車クラス
```
class Car {
  private Engine  en = new HondaEngine();
  private Wheel   wh = new BridgestoneWheel();
  private Battery bt = new PanasonicBattery();
  // ...
}
```
車のパーツが決め打ちである。

Carクラスをテストしたい場合や他のEngineクラスに変更したい場合、コードを書き換えないとできないことになって面倒!

依存性の低い(注入している)コードは…
誰か書いて下さい! (他人に依存)

基本的にこんな感じでコーディングすると思います。

Engine, Wheel, Battery クラスを作る
上記を継承(Javaなら implements)して、各メーカーのクラスを作る (PanasonicBattery()など)
Carクラスにセッターを作る (setBattery() など)
setBattery(new PanasonicBattery()) で注入

