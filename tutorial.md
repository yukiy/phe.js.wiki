##PHE.jsとは
Picture Happiness on Earthワークショップ用に開発されたJavascriptのライブラリです。  
d3.jsという世界中で使われているライブラリをベースにしていて、本来の機能を限定する代わりに、初めてプログラミングする人でも簡単に地図の描画ができるようにしてします。

ファイル構成は以下のようになっています。
![](./img/directories.png)
"phe.js"フォルダの下にある各フォルダが、地図を一つ作るにあたっての１セットです。  
別の地図を作りたくなったら、フォルダごとコピーして増やしていきます。  
※画像では、"myapp"というフォルダ名になっていますが、フォルダ名は自由です。


##チュートリアル
コピーしたフォルダ > js > main.jsにプログラムを書き込んでいきます。  
最初にファイルはこのようになっています。

	function pictureHappinessOnEarth(){
	
	}	
		
	

これから、pictureHappinessOnEarth(){ }に、プログラムを書き込んでいきます。

下の方にあるmouseClick, mouseDown, mouseMoveは、インタラクションを作りたいときに使用します。（中級者向け）

 <div style="page-break-before:always"></div>
 
---

###白地図を描く
まずは、drawBaseMap()で白地図を描いてみます。

	function pictureHappinessOnEarth(){

		drawBaseMap();

	}	

![baseMap](./img/01.png)

 <div style="page-break-before:always"></div>

---

###海と陸に色を設定する

次に、makeOceanColor()で海の色を青に設定し、マップの描画オプションを設定することで、塗りつぶしの色(fillColor)を緑にしてみます。

	function pictureHappinessOnEarth(){

		makeOceanColor("blue"); //海（湖含む）の色を青に
	
		var option = {
			fillColor : "green" //塗りつぶしの色を緑に
		}
		drawBaseMap(option);
	}

![baseMap](./img/2.png)

 <div style="page-break-before:always"></div>
 
---

###国境を描く

追加で、drawBorders()で国境を、drawGraticule()で緯度経度線を描いてみましょう。

	function pictureHappinessOnEarth(){

		makeOceanColor("blue");
	
		var option = {
			fillColor : "green"
		}
		drawBaseMap(option);

		drawBorders();

		drawGraticule();
	}

![baseMap](./img/3.png)
	
 <div style="page-break-before:always"></div>
 
---

###国境線の見た目を設定する

線が少し見づらいので、optionで見やすくします。

	function pictureHappinessOnEarth(){
	
		makeOceanColor("blue");
	
		var option = {
			fillColor : "green"
		}
		drawBaseMap(option);
	
		var borderOptions = {
			strokeColor : "red", //線の色を赤に
			strokeWidth : "1px", //線の太さを1pxに
			strokeOpacity : "0.8" //線の透明度を0.8に
		}
		drawBorders(borderOptions);
	
		var gratiOptions = {
			strokeColor : "white",　//線の色を白に
			strokeWidth : "0.5px",　//線の太さを0.5pxに
			strokeOpacity : "0.5", //線の透明度を0.5に
			strokeDasharray : "2 2" //線が2、空白が2を繰り返す点線にする
		}
		drawGraticule(gratiOptions);
	}
![baseMap](./img/4.png)

 <div style="page-break-before:always"></div>
 
---

###国別に色をつける
国別に色をつけてみます。国の指定には、ISO3166-1で定められている番号を使います。
日本は392、南極は10です。[国番号はこちらを参考](https://ja.wikipedia.org/wiki/ISO_3166-1)

	function pictureHappinessOnEarth(){
	
		makeOceanColor("blue");
	
		var option = {
			fillColor : "green"
		}
		drawBaseMap(option);
	
		var borderOptions = {
			strokeColor : "red",
			strokeWidth : "1px",
			strokeOpacity : "0.8"
		}
		drawBorders(borderOptions);
	
		var gratiOptions = {
			strokeColor : "white",
			strokeWidth : "0.5px",
			strokeOpacity : "0.5",
			strokeDasharray : "2 2"
		}
		drawGraticule(gratiOptions);

		drawCountry(392, {fillColor: "red"} );//日本を赤で塗りつぶす
		drawCountry(10, {fillColor: "white"} );//南極を白で塗りつぶす

	}
![baseMap](./img/5.png)

国番号は、_dataフォルダの中に入っているcountries.csvや、[Wikipedia](https://ja.wikipedia.org/wiki/ISO_3166-1)などから直接探してもよいですが、以下の

	countryList.getDataFromName(国名).ISO31661_numeric

を使うと、プログラム上で、国の名前から番号を取得できます。<br/>

	//例）日本の番号を取得して、drawCountryする
	var countryNum = countryList.getDataFromName("japan").ISO31661_numeric;
	drawCountry(countryNum, {fillColor: "red"} );
	
 <div style="page-break-before:always"></div>
 
---

###データを読み込んで可視化する（中級）
readData()を使用することで、csvデータを読み込むことができます。そして、その値に応じて、国の色を塗り分けることができます。  
※ forループ、if~else、try~catchなど、Javascriptのテクニックが必要になってきます。

例えば以下では、国コード("Country Code")と、2011年のエネルギー消費量("2011")が書かれたデータを読み込んで、値に応じて、色の色相を変化させてます。

	function pictureHappinessOnEarth(){
	
		makeOceanColor("blue");
		drawBaseMap();
		drawBorders();
		drawGraticule();

		//---読み込むファイルの名前と、読み込み終了後の処理を記述する。
		readData("energy.csv", function(data){
			//---ここから下が、データを読み込んだ後の処理。

			//---読み込んだデータの中から、"2011"という名前の付いた項目の最大値(max)と最小値(min)を取得する
			var valRange = getDataRange(data, "2011");
	
			//---データを順に読み、値（score）に応じて、色(hsl)のh(色相)を変更する。
			for(var i=0; i<data.length; i++){
				var score = data[i]["2011"];
				if(score == ""){
					score = 0;
				}else{
					var countryCode = data[i]["Country Code"];
					var h = mapValue(score, valRange.min, valRange.max, 0, 180);
					try{
						var countryNum = countryList.getDataFromISOAlpha3(countryCode).ISO31661_numeric;
						drawCountry(countryNum, { fillColor : hsl(h, "100%","50%")});
					}
					catch(e){
						console.log("no found code: " + countryCode);
					}	
				} 
			}
		})

 <div style="page-break-before:always"></div>

![baseMap](./img/6.png)

元のデータはこんなかんじです↓
![](./img/datatable.png)

 <div style="page-break-before:always"></div>
 
---

###地図上に線を引く
drawLineを使うと、線を引くことができます。

	function pictureHappinessOnEarth(){
	
		makeOceanColor("blue");
		drawBaseMap();
		drawBorders();
		drawGraticule();
	
		/* 北京、東京、パースの順に線を引く */
		var beijing = [116.398640, 40.006053];
		var tokyo = [139.777194, 35.619481];
		var perth = [115.860457, -31.950527];
		var lngLatArray = [beijing, tokyo, perth];
	
		var options = {
			strokeWidth : "4px",
			strokeColor : "red"
		}
		drawLine(lngLatArray, options);	
	}
![baseMap](./img/7.png)
	
	function pictureHappinessOnEarth(){
	
		makeOceanColor("blue");
		drawBaseMap();
		drawBorders();
		drawGraticule();
	
		/* パースから東京、北京それぞれに違う線を引く */
		var beijing = [116.398640, 40.006053];
		var tokyo = [139.777194, 35.619481];
		var perth = [115.860457, -31.950527];
	
		var lngLatArray1 = [perth, tokyo];
		var options1 = {
			strokeWidth : "4px",
			strokeColor : "red"
		}
		drawLine(lngLatArray1, options1);
	
		var lngLatArray2 = [perth, beijing];
		var options2 = {
			strokeWidth : "4px",
			strokeColor : "yellow"
		}
		drawLine(lngLatArray2, options2);
	}
![baseMap](./img/8.png)

 <div style="page-break-before:always"></div>
 
---

###地図の中心を設定する

setCenter(緯度経度)を使うと、地図の中心地を変えることができます。このとき、地図は正距円筒法図法に従って形を変えます。  
※ setCenter()はdrawする前に呼んでください。

日本の東京をを中心にした地図を描く。


	function pictureHappinessOnEarth(){	
	
		var tokyo = [139.777194, 35.619481];
		setCenter(tokyo);
		
		makeOceanColor("grey");
		drawBaseMap();
		drawBorders();
		drawGraticule({strokeColor:"black"});
	}
![baseMap](./img/9.png)

 <div style="page-break-before:always"></div>

オーストラリアのパースを中心にした地図を描く。

	function pictureHappinessOnEarth(){	
	
		var perth = [115.860457, -31.950527];
		setCenter(perth);
		
		makeOceanColor("grey");
		drawBaseMap();
		drawBorders();
		drawGraticule({strokeColor:"black"});
	}
![baseMap](./img/10.png)		

 <div style="page-break-before:always"></div>

--- 

##インタラクション(中級)
pictureHappinessOnEarth()の"外"に以下のコードを書くことで、マウスのクリックや動きに反応したプログラムが書けるようになります。

	function pictureHappinessOnEarth(){
		makeOceanColor("blue");
		drawBaseMap();
		drawBorders();
		drawGraticule();
	}

	function mouseClick(position){
		console.log(position);
		updateCenter([position.lng, position.lat]);
	}

	function mouseDown(position){
		console.log(position);
	}

	function mouseMove(position){
		console.log(position);
	}



--- 


##画像の書き出し
画面左下のボタンを押すことで、描いた地図を書き出すことができます。
![](./img/exportbtn.png)

"Export as PNG" : png形式で書き出します。ボタンを押すと自動的にダウンロードされます。  

"Export as SVG" : svg形式で書き出します。ボタンを押すと別タブで画像が開くので、それを 右クリック > "別名で保存" で保存できます。

	