進階功能
===============

## 筆記頁面的模板
筆記頁面模板位於 ``<ScrapBook 目錄>/notex_template.html``（如果沒有此檔案，請建立一個新筆記頁面，就會自動產生），決定這本 ScrapBook 建立新筆記頁面時預先填入的內容。

筆記頁面模板可使用以下特殊參數，在建立筆記頁面時，會依情況填入適當的值：
* ``<%NOTE_TITLE%>``：填入筆記標題，建立子頁面時，會填入子頁面的檔名（不含 ``.html``）。例如可放在標題中 ``<title><%NOTE_TITLE%></title>``。
* ``<%SCRAPBOOK_DIR%>``：填入 ScrapBook 目錄相對路徑，可用於連結這本 ScrapBook 中所有資料的共用資源。例如 ``<link rel="stylesheet" href="<%SCRAPBOOK_DIR%>/common.css">``。
* ``<%DATA_DIR%>``：填入該則資料之主目錄的相對路徑，可用於連結該資料（所有子頁面）的共用資源。例如 ``<script src="<%DATA_DIR%>/scripts/jQuery.js"></script>``。

此外，也可以使用一些 ScrapBook X 專用的特殊屬性：
* ``data-sb-obj="title"``：儲存頁面時，有此屬性設定的元素會自動填入頁面的標題。
* ``data-sb-obj="title-src"``：有此屬性設定且含有文字內容的 HTML 元素，在儲存頁面時，頁面標題及其他所有 ``data-sb-obj="title"`` 和 ``data-sb-obj="title-src"`` 的 HTML 元素的內容皆會填入其文字內容；如有多個元素符合此條件，取最後一個值作為填入的內容。如果頁面為資料主頁（位於 ``<ScrapBook目錄>/data/<id>/index.html`` 者），資料的標題也會填入其文字內容（如有使用這種元素，就不要從 ScrapBook 側欄或編輯工具列更改標題了，每次儲存頁面都會被取代掉的）。

### 模板範例

模板範例一：（預設）
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title data-sb-obj="title"><%NOTE_TITLE%></title>
</head>
<body><%NOTE_TITLE%></body>
</html>
```

模板範例二：（加上主標題及公用樣式表）
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title data-sb-obj="title"><%NOTE_TITLE%></title>
  <link rel="stylesheet" href="<%SCRAPBOOK_DIR%>/common.css">
</head>
<body>
<h1 data-sb-obj="title-src"><%NOTE_TITLE%></h1>
<hr>
</body>
</html>
```