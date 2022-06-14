# HTML

HTML (HyperText Markup Language, 超文字標示語言) 是用來編寫網頁 (web pages) 的基本語言，通常 HTML 會和 CSS 及 JavaScript 一起使用來開發網頁應用程式。

### 基本架構
``<!DOCTYPE html>定義此文件是 HTML5 文件``  
``<html>是 HTML 頁面的根元素</html>``  
``<head>包含有關 HTML 頁面的資訊</head>``  
``<title>顯示在瀏覽器的標題列或頁面的選項卡中</title>``  
``<body>定義文檔的正文，且是所有可見內容（如標題、段落、圖像、超連結、表格、清單等）的容器。</body>``  

### meta 標籤
```
<meta charset="指定網頁內容是用什麼編碼">
<meta name="description" content="放上網站或服務的一些描述"/>
<meta name="keywords" content="可放入一些關鍵字"/>
<meta name="author" content="放上出版者的資訊"/>
<meta name="generator" content="編輯器名稱"/>
<meta name="copyright" content="版權歸屬"/>
<meta name="distribution" content="發佈所在地區"/>
```

### 字型
h1~h6 字體由大到小，p 為段落
```
<h1>h1字型</h1>
<h2>h2字型</h2>
<h3>h3字型</h3>
<h4>h4字型</h4>
<h5>h5字型</h5>
<h6>h6字型</h6>
<p>p字型</p>
換行 <br/>
加一條水平線 <hr/>
```

### 圖片
```
<img src="圖.png or 圖片位置" alt = "若圖片無法顯示，顯示此處輸入的文字" width="圖片寬度" height = "圖片高度">
```
若只調整 width 圖片會等比例縮

### 文本
```
<b>粗體文本</b> 
<strong>重要文本</strong>
<i>斜體文本</i>
<em>強調文本</em>
<mark>標記文本</mark>
<small>較小的文字</small>
<del>刪除的文字</del>
<ins>插入文字</ins>
<sub>下標文本</sub>
<sup>上標文字</sup>
```

### 引文
```
<blockquote>會透過縮排來呈現</blockquote>
<q>行內引文，適用於不須換行的短引文</q>
```

### 縮寫
```
<abbr title="全名，屬標移至縮寫時會在旁篇出現較小字的全名">縮寫的文字</abbr>
```

### 聯繫信息
```
<address>提供了某个人或某个组织的聯繫信息</address>
<cite>作品的標題，以斜體呈現(人名不算)</cite>
```

### 字串顛倒
```
<bdo dir="rtl">裡面的文字位左右交換</bdo>
輸出結果:換交右左位字文的面裡
```

### 註解
```
<!--解釋-->瀏覽器不會顯示註釋
```

### 網站連結
``<a href = "網站連結">顯示在網站的字</a>``  
``<a href="網站連結" target="指定打開連結文件的位置">``
```
<a href="網站連結" target="_self">預設值。在單擊文檔時所在的同一視窗/選項卡中打開文檔
<a href="網站連結" target="_blank">在新視窗中打開文件或分頁頁
<a href="網站連結" target="_parent">在父框架中打開文件
<a href="網站連結" target="_top">在視窗的正文中打開文件
```
* **圖像連結**
```
<a href="default.asp">
<img src="圖片" alt="請見圖片部分解釋">
</a>
```
* **允許他人發送電子郵件  **
``<a href="mailto:信箱">Send email</a>``

* **按鈕連結**
``<button onclick="網址='default.asp'">按鈕上的字</button>``

* **標題連結**
``<a href="網址" title="屬標移至標籤上時標籤上時會在旁篇出現較小的字">標籤名稱</a>``

### 表格
``<tr>代表行</tr>``  
``<td>代表數據</td>``
```
<table>
  <tr>
    <td>位置1-1</td>
    <td>位置2-1</td>
    <td>位置3-1</td>
  </tr>
  <tr>
    <td>位置1-2</td>
    <td>位置2-2</td>
    <td>位置3-2</td>
</table>
```

### 清單
```
<li>列表事項</li>
<ul>黑色小圓</ul>沒排序
<ol>數字排列</ol>有排序
<dl>描述清單</dl>
<dt>項目</dt>
<dd>對項目的描述</dd>
```

### 區塊
```
<div>框住一個大區塊</div>
<span>標記部分文本或部分文檔</span>
```

### 表單
``<form>表單</form>``
```
<input type="text">單行文字輸入欄位  
<input type="radio">單選按鈕  
<input type="checkbox">複選按鈕  
<input type="submit">提交按鈕  
<input type="button">可按下的按鈕
```
``<select>選項清單</select>``  
`` <option value="選項">選項名稱</option>``  
``<option value="選項" selected>預選取選項</option>>``

```
<label for="question">問題</label>
<select id="question" name="question" size="可見值的數量" multiple允許選擇多個值>
  <option value="選項一">選項一</option>
  <option value="選項二">選項二</option>
  <option value="選項三">選項三</option>
  <option value="選項四">選項四</option>
</select>
```  

``<textarea>多行輸入欄位</textarea>``
```
<textarea name="message" rows="行數" cols="列的自數">
一段文章
</textarea>
```

``<button>可按按鈕</button>``  
``<button type="button" onclick="想執行的事">按鈕上的字</button>``

``<fieldset>對表單中的數據進行分組</fieldset>``
```
<fieldset>
    <legend>標題</legend>
    <label for="fname">First name:</label><br>
    <input type="text" id="fname" name="fname" value="John"><br>
    <label for="lname">Last name:</label><br>
    <input type="text" id="lname" name="lname" value="Doe"><br><br>
    <input type="submit" value="Submit">
</fieldset>
```

***

# CSS

CSS 是專為定義網頁版面設計（layout）而發明，透過 CSS，我們能指定文件中各項 HTML 元件的視覺樣式。CSS 全名是 Cascading Style Sheets，階層樣式表

### CSS 程式撰寫
``<link rel="stylesheet" href="檔名.css"``  
``<style>使用此標籤可以直接在 .html 檔案中撰寫 CSS 程式碼</style>``

### style
> * style="background-color: 背景顏色;"
> * style="color: 文字顏色;"
> * style="font-family: 字的樣式;"
> * style="font-size: 文字大小;"

### 長度/字體單位
> * px : 絕對單位 固定像素 pixel
> * em : 相對單位 只跟根元素相乘
> * rem: 相對單位 與該父元素相乘

### 色彩示意方式
> * color: #FF3BFF; [色碼表](https://www.toolskk.com/color)
> * color: rgb(123,456,789); 數字分別代表紅綠藍 [調色盤](https://color.adobe.com/zh/create/color-wheel)
> * color: pink; 用色彩的名稱來指定顏色

### background 背景語法
> * background: 背景設定; 一次性定義各種背景屬性
> * background-color: 背景顏色;
> * background-image: 背景圖片;
> * background-size: 背景圖片大小;
> * background-repeat: 背景圖像的重複方式; repeat(重複)、repeat-x(水平重複)、repeat-y(垂直重複)、no-repeat(不重複)
> * background-attachment: 背景圖片位置是否固定; fixed(固定）、 scroll（捲動）
> * background-position: 背景圖片設置初始位置; 水平、垂直（座標值）

### font text文字語法
> * font-family: 字體; 
> * font-size: 字體的大小;
> * color: 文字顏色;
> * font-weight: 文字粗細; normal(普通)、bold(粗體)、bolder(超粗體)、lighter(細體)
> * line-height: 文字行列高度;
> * letter-spacing: 字根字之間的距離;
> * text-decoration: 文本的修飾線外觀;
> * text-align: 文字對齊; left(向左對齊)、right(向右對齊)、center(置中對齊)、justify(左右對齊本文)

### padding 內距語法
> * padding: auto; 讓瀏覽器自行設定
> * padding-top：上方的內距
> * padding-bottom：下方的內距
> * padding-right：右方的內距
> * padding-left：左方的內距

### border 邊框語法
> * border-style: 邊框樣式; none(無邊框)、dotted(點線)、dashed(虛線)、solid(實線)...
> * border-width: 邊框寬度;
> * border-color: 邊框顏色;

### margin 外距語法
> * margin: auto; 讓瀏覽器自行設定
> * margin-top：上方的外距
> * margin-bottom：下方的外距
> * margin-right：右方的外距
> * margin-left：左方的外距

![image](https://miro.medium.com/max/294/1*JcgXHdlQ2u2EZCOo8ULQIg.png)  
▲[圖片來源](https://medium.com/change-or-die/css-%E5%85%A5%E9%96%80%E7%AD%86%E8%A8%98-%E4%B8%80-box-model-box-sizing-56ddc49ac89e)

### float Property(浮動):
> * float: left; 浮動其容器左側
> * float: right 浮動到容器右側
> * float: none; 不浮動
> * float: inherit; 繼承其父元素的浮點值

***

# JavaScript

JavaScript是一種直譯式、基於原型(prototype based)的物件導向程式語言，但又具有函數式程式設計(Functional programming)的特性。

### JavaScript 程式撰寫
``<script src=""檔名.js"></script>``  
``<script>使用此標籤可以直接在 .html 檔案中撰寫 JavaScript 程式碼</script>``

### 資料型態
**規則**
1. 只能是英文、數字、$或_的組合
1. 開頭不為數字  

* 原始型態（primitive types）
> 1. string（字串）：例如 "Hello World"
> 1. number（數字）：例如 1、3.14159、NaN（無效的數字）
> 1. boolean（真偽值）： ture 和 false
> 1. null： no value（沒有值存在）
> 1. undefined： absence（值不存在）

* 物件型態（object types）
> 1. array（陣列）：例如 [1, 2, 3]
> 1. function（函式）

### 陣列(Array)

* 建立陣列
```
var fruits = ['Apple', 'Banana'];
console.log(fruits.length);

輸出:
2
```

* 取得陣列項目
```
var first = fruits[0];
var last = fruits[fruits.length - 1];

輸出:
Apple
Banana
```

* 迭代陣列
```
fruits.forEach(function(item, index, array) 
{
  console.log(item, index);
});

輸出:
Apple 0
Banana 1
```

* 加入項目至陣列末端
```
var newLength = fruits.push('Orange');

輸出:
["Apple", "Banana", "Orange"]
```

* 拿掉陣列末端項目
```
var last = fruits.pop();

輸出:
["Apple", "Banana"];
```

* 拿掉陣列前端項目
```
var first = fruits.shift();

輸出:
["Banana"];
```

* 加入項目至陣列前端
```
var newLength = fruits.unshift('Strawberry');

輸出:
["Strawberry", "Banana"];
```

* 在陣列中尋找項目的索引
```
fruits.push('Mango');
var pos = fruits.indexOf('Banana');

輸出:
["Strawberry", "Banana", "Mango"]
1
```

* 移除指定索引位置的項目
```
var removedItem = fruits.splice(pos, 1);

輸出:
["Strawberry", "Mango"]
```

* 移除指定索引位置起的多個項目
```
var vegetables = ['Cabbage', 'Turnip', 'Radish', 'Carrot'];
console.log(vegetables);
var pos = 1, n = 2;
var removedItems = vegetables.splice(pos, n);
console.log(vegetables);
console.log(removedItems);

輸出:
["Cabbage", "Turnip", "Radish", "Carrot"]
["Cabbage", "Carrot"]
["Turnip", "Radish"]
```

* 複製陣列
```
var shallowCopy = fruits.slice();

輸出:
["Strawberry", "Mango"]
```

### 迴圈(Loop)

* 常見的迴圈
> 1. for ``for ([初始表達式]; [條件式]; [遞增表達式]) {陳述式}``
> 1. while ``while (條件式) {陳述式}``
> 1. do...while ``do {陳述式} while (條件式);

* for 迴圈
```
const cars = ["BMW", "Volvo", "Saab", "Ford", "Fiat", "Audi"];
let text = "";
for (let i = 0; i < cars.length; i++) 
{
  text += cars[i] + "<br>";
}
document.getElementById("demo").innerHTML = text;

輸出:
BMW
Volvo
Saab
Ford
Fiat
Audi
```

* while 迴圈
```
let text = "";
var i = 0;
while (i < 10) 
{
  text += "<br>The number is " + i;
  i++;
}
document.getElementById("demo").innerHTML = text;

輸出:
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
The number is 5
The number is 6
The number is 7
The number is 8
The number is 9
```

* do...while 迴圈
```
let text = ""
let i = 0;
do 
{
  text += "<br>The number is " + i;
  i++;
}
while (i < 10);  
document.getElementById("demo").innerHTML = text;

輸出:
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
The number is 5
The number is 6
The number is 7
The number is 8
The number is 9
```

### 函式(Function)

* 定義函式
> 1. 函式的名稱。
> 1. 在()中，並由逗號區隔的一個函式參數列表。
> 1. 在{}中，用於定義函式功能的一些JavaScript語句。

* 呼叫函式
``square(5);``

* 範例
```
function myFunction(p1, p2) 
{
  return p1 * p2;
}
document.getElementById("demo").innerHTML = myFunction(4, 3);

輸出:
12
```