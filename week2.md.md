# Week2筆記

## 插入圖片：
<img src="img_girl.jpg"(圖檔名) width="500"(寬) height="600"(高)>

<hr>

## 顏色：
color: #ff(紅)00(綠)00(藍)
十六位進制ff二進制是255為最強,綠跟藍皆為0,所以顏色為紅色

<hr>

## 屬性：

屬性最好加上雙引號或單引號“”,''

<hr>

## 段落：
水平線< hr >,最好加斜線< hr/ >

換行符< br >,最好加斜線< br/ >

< pre >以固定寬度的字體顯示，並且保留空格和換行符

<hr>

## HTML樣式

< p>I am normal</p >

< p style="color:red;">I am red</p >

< p style="color:blue;">I am blue</p >

< p style="font-size:50px;">I am big</p >

### 顏色名稱
在HTML中，可以通過使用顏色名稱來指定顏色：

< h1 style="background-color:Tomato;" >Tomato< /h1 > (紅色)

< h1 style="background-color:Orange;" >Orange< /h1 > (橘色)

< h1 style="background-color:DodgerBlue;" >DodgerBlue< /h1 > (道奇藍色)

<  h1 style="background-color:MediumSeaGreen;" >MediumSeaGreen< /h1 > (中海綠色)

< h1 style="background-color:Gray;" >Gray< /h1 > (灰色)

< h1 style="background-color:SlateBlue;" >SlateBlue< /h1 > (板岩藍)

< h1 style="background-color:Violet;" >Violet< /h1 > (紫色)

< h1 style="background-color:LightGray;" >LightGray< /h1 > (淺灰)

<hr>

## HTML樣式-CSS
CSS代表級聯樣式表。

CSS節省了大量工作。它可以一次控制多個網頁的佈局。

## 使用CSS
可以通過3種方式將CSS添加到HTML文檔中：

內聯-通過使用styleHTML元素內的屬性

內部-使用< style >本< head >節中的元素

外部-通過使用< link > 元素鏈接到外部CSS文件

## 內聯CSS
內聯CSS用於將唯一樣式應用於單個HTML元素。

內聯CSS使用styleHTML元素的屬性。

以下示例將< h1 >元素的文本顏色設置為藍色，並將元素的文本顏色設置< p >為紅色：

## 內部CSS
內部CSS用於為單個HTML頁面定義樣式。

< head >在< style >元素的HTML頁面部分中定義了內部CSS 。

下面的示例將所有< h1 >元素（在該頁面上）的文本顏色設置為藍色，並將所有< p >元素的文本顏色設置為紅色。此外，頁面將顯示為“ powderblue”背景色： 

## 外部CSS
外部樣式表用於定義許多HTML頁面的樣式。

要使用外部樣式表，請在< head >每個HTML頁面的部分中添加指向其的鏈接：

<hr>

## HTML輸入類型
以下是可以在HTML中使用的不同輸入類型：

< input type="button" > (按鈕)

< input type="checkbox" > (確認方塊)

< input type="color" > (顏色)

< input type="date" > (檔案)

< input type="datetime-local" > (輸入日期和時間的輸入控件)

< input type="email" > (電子郵件)

< input type="file" > (文件)

< input type="hidden" > (隱藏欄位)

< input type="image" > (圖片)

< input type="month" > (創造一個方便輸入年份或月份的一個 < input >)

< input type="number" > (數字)

< input type="password" > (密碼)

< input type="radio" > (<input>的 radio 類型元素繪製渲染為小型圓圈圖表，填充即為激活，並在之前描述額替換（checkbox）類型。單選按鈕允許您選擇單個的值來提交表單。)

< input type="range" > ()

< input type="reset" >

< input type="search" >

<input type="submit">

<input type="tel">

<input type="text">

<input type="time">

<input type="url">

<hr>

## 章節總結
<pre>
所有HTML元素都可以具有屬性
的href屬性 <a>指定鏈接轉到的頁面的URL
的src屬性 <img>指定要顯示的圖像的路徑
的width和height屬性<img>提供圖片的尺寸信息
的alt屬性 <img>提供圖像的備用文本
該style屬性用於向元素添加樣式，例如顏色，字體，大小等。
標籤的lang屬性<html>聲明網頁的語言
該title屬性定義有關元素的一些額外信息
</pre>

# 部分內容來源自(https://www.w3schools.com/)
# 補充:
![image](https://github.com/weng0418/wp109b/blob/main/homework/jpg/Week2.jpg)