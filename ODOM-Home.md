# ODOM仕様書 
# [ODOM (Object to DOM) formula]



ODOMとは、特有の記法に沿って創られたObject構造体から

DOM(Document Object Model)を生成するライブラリである。


平易すると、HTMLの構造を模したツリーオブジェクトから

HTMLやXMLノードツリーを生成するものである。



類似したものにJXON等があるが、ODOMとは記法の点で異なる。



## ODOM記法

大きく分けて三種類と一つのプロパティが含まれる。

* **(_Array_型) elements**

 （複数の）要素ノードを定義するプロパティ。

 兄弟要素をオブジェクト配列として含むことができ、

 一つのelementsプロパティには、必ず

 有効な**tagName**プロパティが一つ含まれる。

 このプロパティはelements（子孫要素）や以下の

 attributes、textプロパティを含めることができる。

 * **(_String_型) tagName**

   生成する要素名のプロパティ。

 * **(_Hash_型) attributes**

   （複数の）属性ノードを定義するプロパティ。

    属性ノードはキーと値のペアが一つのHashで一括定義することができる。

    このプロパティにelementsプロパティを含めてはいけない。また、

    親となるプロパティはelementsプロパティでなくてはならない。

 * **(_String_型) text**

   テキストノードを定義するプロパティ。



以上をまとめると、ODOMオブジェクトは以下の様に記される。

object = {

 elements:[

  {

   tagName:'兄要素',

   elements:[

    {

     tagName:'兄の子要素',

     text:'文字列・文章'

    }

   ]

  },

  {

   tagName:'弟要素',

   elements:[

    {

      tagName:'弟の子要素',

      elements:[

       {

        tagName:'弟の孫要素'

       }

      ],

      attributes:{'属性１':'１の値','属性２':'２の値'}

    }

   ]

  }

]

};

生成されるDOMツリー

<兄要素>

<兄の子要素>文字列・文章</兄の子要素>

</兄要素>

<弟要素>

<弟の子要素 属性１="１の値" 属性２="２の値">
<弟の孫要素 />
</弟の子要素>

</弟要素>


## クラス・メソッド

* **ODOMObject**クラス

 _ODOMObject_ = **new ODOM(_object_)** // objectからODOMObjectを生成する。

 * **(_Object_型) object**

   ODOM記法に沿ったobject

 * **(_ODOMObject_型) ODOMObject**

   ODOMObjectのメソッドを使えるようにするために検証されたODOMObject。


* **toDOM()**メソッド

 _DOMNodes_ = **_ODOMObject_.toDOM(_documentObject_)** // ODOMObjectからDOMNodeListsObjectを生成する。

 * **(_documentObject_型) documentObject**

    DOMノードを生成するためのdocumentオブジェクト。

    省略時はブラウザオブジェクトのdocumentが使用される。

 * **(_DOMNodeListsObject_) DOMNodes**

    生成されたDOMノード。DOMノードオブジェクトの配列として返ってくる。

* **toDOMString()**メソッド

 _DOMString_ = **_ODOMObject_.toDOMString(_documentObject_)** // ODOMObjectからDOM文字列を生成する。

 * **(_documentObject_型) documentObject**

    DOMノードを生成するためのdocumentオブジェクト。

    省略時はブラウザオブジェクトのdocumentが使用される。

 * **(_String_型) DOMString**

   生成されたDOMノード文字列。

