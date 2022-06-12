# HTML

HTML (HyperText Markup Language, 超文字標示語言) 是用來編寫網頁 (web pages) 的基本語言，通常 HTML 會和 CSS 及 [JavaScript](https://www.fooish.com/javascript/) 一起使用來開發網頁應用程式。

### 基本架構
``<!DOCTYPE html>定義此文件是 HTML5 文件``  
``<html>是 HTML 頁面的根元素</html>``  
``<head>包含有關 HTML 頁面的資訊</head>``  
``<title>顯示在瀏覽器的標題列或頁面的選項卡中</title>``  
``<body>定義文檔的正文，且是所有可見內容（如標題、段落、圖像、超連結、表格、清單等）的容器。</body>``  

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


### 網站連結
```
<a href = "網站連結">顯示在網站的字</a>
```

### 圖片
```
<img src="圖.png or 圖片位置" alt = "若圖片無法顯示，顯示此處輸入的文字" width="圖片寬度" height = "圖片高度">
```
若只調整 width 圖片會等比例縮`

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
<abbr title="全名，屬標一道縮寫時會在旁篇出現較小字的全名">縮寫的文字</abbr>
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



