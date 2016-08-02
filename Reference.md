## 描画する関数
| Methods | 引数| リターン | Description | 
|:---|:---|:---|:---|
| makeOceanColor()	| [colorCode](#colorCode)|-| 海の色を設定する。 |
| drawGraticule()	| [drawOptions](#drawOptions)|-| 緯度経度線を描く。 | 
| drawBaseMap() 		| [drawOptions](#drawOptions)|-| 白地図を描く。 |
| drawBorders()		| [drawOptions](#drawOptions)|-|  国境を描く。 | 
| drawCountry()		| countryCode, [drawOptions](#drawOptions)|-| 指定した国を描く。 |
| drawText()			|text, lngLat, [drawOptions](#drawOptions)|-| テキストを描く。 |  


---
### drawOptions： 描画の設定
描画系の関数では、オプションを設定することで、線の太さや塗りつぶしの色などを設定することができます。

	var drawOptions = {
		strokeWidth : "0.5px",
		strokeColor : "#FF0000",
		strokeDasharray : "20, 10, 5, 5, 5, 10",
		fillColor : "#AA9988",
		opacity : "0.8"
	} 
	drawBasemap(drawOptions);

| Properties | Description | Example | 型 | 
|:---|:---|:---|:---|:---|
| strokeWidth			| 線の太さを設定する。|"0.5px"| String|  
| strokeColor			| 線の色を設定する。|"#777"| String|  
| strokeDasharray	| 線の点線の間隔を設定する。|"20,10,5,5,5,10" | String| 
| fillColor			| 塗りつぶしの色を設定する。|"#FFF"| String| 
| opacity				| 透明度を設定する。(0が完全に透明、1.0が透明なし)|"0.8"| String|

---
###colorCode：色の指定
色の指定方法は複数あります。どれを使ってもよいです。

	/* 以下はすべて赤 */
	"red"					//英語名で指定
	"hsl(0, 100%, 50%)"		//色相（Hue）、彩度（Saturation）、輝度（Lightness）で指定
	"rgb(255, 0, 0)"		//赤(Red)、緑(Green)、青(Blue)で指定
	"#FF0000"				//RGBを16進数で指定
	"#F00"					//RGBを16進数で指定（簡易バージョン）
	
どんな色があるかは、以下のサイトなどを参考にしてください。

[HTML Color Names - W3Schools](http://www.w3schools.com/colors/colors_names.asp)
[](https://developer.mozilla.org/ja/docs/Web/CSS/color_value)



---
## 色を指定する関数
| Methods | Description |
|:--------|:------------|
|rgb()		|Red, Green, Blue で色を指定する。
|rgba()	|Red, Green, Blue, Alpha で色を指定する。
|hsl()		|Hue, Saturation, Lightness で色を指定する。


---
## 座標を計算する関数
| Methods | 引数| リターン | Description |
|:---|:---|:---|:---|
|XY2LngLat()		|xy|lngLat|ブラウザ上のXY座標を緯度経度に変換する。|
|lngLat2XY()		|lngLat|xy|緯度経度をブラウザ上のXY座標に変換する。|
|invertCoord()	|lngLat|lngLat|緯度と経度を入れ替える。|
|setCenter()		|lngLat|-|指定した緯度経度を地図の中心に設定する。|

### xy：xy座標
ブラウザ上の座標です。配列で指定します。

	var xy = [100, 200];

###lngLat：緯度経度
緯度（latitude）経度（longitude）は、配列で指定します。<br/>
※順番は、「経度（longitude), 緯度（latitude）」になっていることに注意してください。

	/* 東京（都庁）の緯度経度 */
	var tokyoLngLat = [139.691706, 35.689487]; //経度、緯度の順で指定


---
##データを操作する関数
| Methods | 引数| リターン | Description | 
|:---|:---|:---|:---|
|readData()		|filename, callback| - | csvファイルからデータを読み込む。|
|getDataRange()	|data, dataName|{min: minVal, max: maxVal}|データの最小値と最大値を解析する。|
|mergeData()		||||
|mapValue()		|val1, min1, max1, min2, max2|val2|ある数字を他のレンジにマッピングする。|

## DOM
### selectById()


