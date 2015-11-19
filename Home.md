# ODOM仕様書

## ODOM記法

大きく分けて三種類のプロパティが含まれる。

* (Array型) elements

 （複数の）要素ノードを定義するプロパティ。

 兄弟要素をオブジェクト配列として含むことができ、

 一つのelementsプロパティには、必ず

 有効なtagNameプロパティが一つ含まれる。

 このプロパティはelements（子孫要素）や以下の

 attributes、textプロパティを含めることができる。


* (Hash型) attributes

 （複数の）属性ノードを定義するプロパティ。

 属性ノードはキーと値のペアが一つのHashで一括定義することができる。

 このプロパティにelementsプロパティを含めてはいけない。また、

 上のプロパティはelementsプロパティでなくてはならない。

* (String型) text

 テキストノードを定義するプロパティ。



以上をまとめると、ODOMオブジェクトは以下の様に記される。

`object = {`
 `elements:[`
  `{`
   `tagName:'兄要素',`
   `elements:[`
    `{`
     `tagName:'兄の子要素',`
     `text:'文字列文章'`
    `}`
   `]`
  `},`
  `{`
   `tagName:'弟要素',`
   `elements:[`
    `{`
      `tagName:'弟の子要素',`
      `elements:[`
       `{`
        `tagName:'弟の孫要素'`
       `}`
      `],`
      `attributes:{'属性１':'１の値','属性２':'２の値'}`
    `}`
   `]`
  `}`
`]`
`};`


## 使い方

* ODOMObjectクラス

 ODOMObject = new ODOM(object) //objectからODOMObjectを生成する。

 (Object型) object

 ODOM記法に沿ったobject

 (ODOMObject型) ODOMObject

 ODOMObjectのメソッドを使えるようにするために検証されたODOMObject。


* toDOM()メソッド

 DOMNodes = ODOMObject.toDOM(documentObject) //ODOMObjectからDOMNodeListsObjectを生成する。

 (documentObject) documentObject

 DOMノードを生成するためのdocumentオブジェクト。

 省略時はブラウザオブジェクトのdocumentが使用される。

 (DOMNodeListsObject) DOMNodes

 生成されたDOMノード。DOMノード配列として返ってくる。

* toDOMString()メソッド

DOMString = ODOMObject.toDOMString(documentObject) //ODOMObjectからDOM文字列を生成する。
