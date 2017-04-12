#Reference

---

## 描画する関数
| Methods          | 引数                                       | リターン | Description                                                                            |
| :---             | :---                                       | :---     | :---                                                                                   |
| makeOceanColor() | [colorCode](#colorCode)                    | -        | 海の色を設定する。                                                                     |
| drawBaseMap()    | [drawOptions](#drawOptions)                | -        | 白地図を描く。                                                                         |
| drawBorders()    | [drawOptions](#drawOptions)                | -        | 国境を描く。                                                                           |
| drawCountry()    | countryCode, [drawOptions](###drawOptions) | -        | 指定した国を描く。                                                                     |
| drawGraticule()  | [drawOptions](#drawOptions)                | -        | 緯度経度線を描く。                                                                     |
| drawLine()       | lngLatArray, [drawOptions](###drawOptions) | -        | 引数で渡した緯度経度の配列を順番に線で結ぶ。（線は平面上の直線ではなく、球面上の直線） |
| drawText()       | text, lngLat, [drawOptions](#drawOptions)  | -        | 指定した緯度経度にテキストを描く。                                                     |


一度、上記のdraw○○()で描画したものを後で更新したい場合は、update○○()を使います。<br/>
プログラム上で、アニメーションやインタラクションを設定したいときに使用します。

| Methods           | 引数                        | リターン | Description            |
| :---              | :---                        | :---     | :---                   |
| updateBaseMap()   | [drawOptions](#drawOptions) | -        | 白地図を更新。         |
| updateBorders()   | [drawOptions](#drawOptions) | -        | 国境を更新。           |
| updateGraticule() | [drawOptions](#drawOptions) | -        | 緯度経度線を描く。     |
| updateCountry()   | countryCode                 | -        | 指定した国を更新。     |
| updateCountries() | -                           | -        | 描画した国を全部更新。 |
| updateLines()     | -                           | -        | 描画した線を全部更新。 |



---
## 色に関する関数
| Methods | 引数                       | リターン | Description |
| :---    | :---                       | :---     | :---        |
| rgb()   | red, green, blue           | String   |             |
| rgba()  | red, green, blue, alpha    | String   |             |
| hsl()   | Hue, Saturation, lightness | String   |             |


---
## 座標を計算する関数
| Methods        | 引数                                                                     | リターン | Description                                                                          |
| :---           | :---                                                                     | :---     | :---                                                                                 |
| XY2LngLat()    | xy                                                                       | lngLat   | ブラウザ上のXY座標を緯度経度に変換する。                                             |
| lngLat2XY()    | lngLat                                                                   | xy       | 緯度経度をブラウザ上のXY座標に変換する。                                             |
| invertCoord()  | lngLat                                                                   | lngLat   | 緯度と経度を入れ替える。                                                             |
| getCenter()    | lngLat                                                                   | lngLat   | 現在の地図の中心の座標を取得する。                                                   |
| setCenter()    | lngLat                                                                   | -        | 指定した緯度経度を地図の中心に設定する。draw○○()で描画するより先に設定してください。 |
| updateCenter() | lngLat                                                                   | -        | 地図の中心を更新。                                                                   |
| rotateMap()    | yaw, pitch                                                               | -        | ---                                                                                  |
| rotateTo()     | startLngLat, distLngLat, frame, speed, callback, isExport, exportOptions | -        | ---                                                                                  |
	

---
## データを操作する関数
| Methods        | 引数                         | リターン                   | Description                            |
| :---           | :---                         | :---                       | :---                                   |
| readData()     | filename, callback           | -                          | csvファイルからデータを読み込む。      |
| getDataRange() | data, dataName               | {min: minVal, max: maxVal} | データの最小値と最大値を解析する。     |
| mapValue()     | val1, min1, max1, min2, max2 | val2                       | ある数字を他のレンジにマッピングする。 |
| random()       | min, max                     | value                      |                                        |


---
## 画像を保存する関数
| Methods        | 引数                         | リターン                   | Description                            |
| :---           | :---                         | :---                       | :---                                   |
| saveImage()    |                              |                            | 地図を画像に変換し、保存する。         |


---
## CountryListの関数
| Methods               | 引数    | リターン | Description |
| :---                  | :---    | :---     | :---        |
| getAllCountriesData() |         |          |             |
| getCountryData()      | Country |          |             |
| getLngLat()           | Country |          |             |
| getISOName()          | Country |          |             |
| getISONumber()        | Country |          |             |
| getCapital()          | Country |          |             |


---
## 各オブジェクトについて

---
### drawOptions： 描画の設定
描画系の関数では、オプションを設定することで、線の太さや塗りつぶしの色などを設定することができます。
   
	//輪郭は太さ0.5pxの赤の点線、塗りつぶしは緑のベースマップを描く。
	var drawOptions = {
		strokeWidth : "0.5px",
		strokeColor : "#FF0000",
		strokeDasharray : "20, 10",
		fillColor : "#00FF00"
	} 
	drawBasemap(drawOptions);

| Properties       | Description                                                  | Example          | type   |
| :---             | :---                                                         | :---             | :---   |
| fillColor        | 塗りつぶしの色を設定する。                                   | "#FFF"           | String |
| fillOpacity      | 塗りつぶしの透明度を設定する。(0が完全に透明、1.0が透明なし) | "0.8"            | String |
| strokeWidth      | 線の太さを設定する。                                         | "0.5px"          | String |
| strokeColor      | 線の色を設定する。                                           | "#777"           | String |
| strokeOpacity    | 線の透明度を設定する。(0が完全に透明、1.0が透明なし)         | "0.8"            | String |
| strokeDasharray  | 線の点線の間隔を設定する。(何も設定しなければ点線にならない) | "20,10,5,5,5,10" | String |
| strokeDashoffset | ...                                                          | 0                | Number |
| strokeLinecap    | ...                                                          | "round"          | String |
| strokeLinejoin   | ...                                                          | "round"          | String |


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
### xy：xy座標
ブラウザ上の座標です。配列で指定します。

	var xy = [100, 200];

---
###lngLat：緯度経度
緯度（latitude）経度（longitude）は、配列で指定します。<br/>
※順番は、「経度（longitude), 緯度（latitude）」になっていることに注意してください。

	/* 東京（お台場）の緯度経度 */
	var tokyoLngLat = [139.777194, 35.619481]; //経度、緯度の順で指定


---
###lngLatArray：緯度経度の配列
drawLine()で、線をどこからどこへ引きたいかを指定するときに使用します。<br/>
「緯度経度の配列」のさらに配列になります。<br/>

	/* 北京、東京、パースの順に線を引く */
	var beijing = [116.398640, 40.006053];
	var tokyo = [139.777194, 35.619481];
	var perth = [115.860457, -31.950527];

	var lngLatArray = [beijing, tokyo, perth];

	drawLine(lngLatArray);

