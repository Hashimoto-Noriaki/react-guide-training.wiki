2022年11月
# export

Reactでは`default export`がありますが、`export`で書くこともできます。

```
import React from "react";

export const ColorMessage = (props) => { //この書き方でもいけます
  //console.log("カラー");
  const { color, children } = props;
  const contentStyle = {
    color, //color: color,を省略
    fontSize: "20px",
    fontWeight: "30px"
  };
  return <p style={contentStyle}>{children}</p>; //propsを渡す
};

//export default ColorMessage;　　//もう一つのexportの書き方

```

```
import React, { useEffect, useState } from "react"; //Reactをインポート
import {ColorMessage} from "./components/ColorMessage";
//省略

```

# export defaultとexportの違い

⚫︎`export default`は***処理を、１つの機能として渡します***。
⚫︎`export`は***変数や定数を複数渡せます***。

***細かい使い方は資料を参考***にしてください。

# 資料

[[https://prograshi.com/language/javascript/export-default-and-export/#:~:text=「export](https://prograshi.com/language/javascript/export-default-and-export/#:~:text=%E3%80%8Cexport) default」と「export」の大きな違いは,export%3A 複数渡せる。](https://prograshi.com/language/javascript/export-default-and-export/#:~:text=%E3%80%8Cexport%20default%E3%80%8D%E3%81%A8%E3%80%8Cexport%E3%80%8D%E3%81%AE%E5%A4%A7%E3%81%8D%E3%81%AA%E9%81%95%E3%81%84%E3%81%AF,export%3A%20%E8%A4%87%E6%95%B0%E6%B8%A1%E3%81%9B%E3%82%8B%E3%80%82)