# 版本歷史

### [Scrapbook X 1.12.5](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.5.xpi)
- 修正：主選單 > [檢視] > [側邊欄] 無法看到 ScrapBook X 項目。


### [Scrapbook X 1.12.4](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.4.xpi)
- 更動：於 about:blank 頁面指定在新分頁開啟筆記時不再將筆記開啟於目前分頁。
- 更動：調整一些內部程式碼，以符合 Firefox 附加元件協議。


### [Scrapbook X 1.12.3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.3.xpi)
- 更動：改善「擷取細節」對話視窗自動修正欄位的智能。
- 更動：如果資料沒有更動，便不會於全文搜尋時自動更新快取。
- 更動：全文搜尋結果中的訊息字串於太長時會自動截斷。
- 更動：全文搜尋結果中的錯誤訊息會以紅色顯示。
- 更動：「輸出 HTML 資料列表」的頁框現在於 URL hash 指向非 index.html 頁面時也會正確標示對應的資料項。
- 更動：「輸出 HTML 資料列表」的搜尋頁面會顯示非 index.html 頁面的子路徑。
- 修正：`<xmp>` 及其後同級節點的內容無法正常擷取。


### [Scrapbook X 1.12.2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.2.xpi)
- 修正：為一些非直接的指令加上 "..." 後綴。
- 更動：改善「計算資料大小」對話視窗最後呈現之總容量大小之計數訊息。
- 更動：「計算資料大小」對話視窗現在可以調整欄位寬度了。
- 更動：改善中文（zh-TW 和 zh-CN）語系檔。


### [Scrapbook X 1.12.1](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.1.xpi)
- 更動：「擷取多重 URL」的「選取區中所有連結」現在可偵測多個選取區中的連結。
- 修正：「擷取多重 URL」的「選取區中所有連結」無法正常作用。
- 修正：多重擷取完成時會發生腳本錯誤，導致對話視窗無法正常關閉且無法顯示擷取完成通知。


### [Scrapbook X 1.12.0](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0.xpi)
- 版本號增為 1.12.0。


### [Scrapbook X 1.12.0a52](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a52.xpi)
- 修正：非 ScrapBook 頁面的 HTML 編輯模式會在切換至其他分頁再切換回來時關閉。


### [Scrapbook X 1.12.0a51](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a51.xpi)
- 修正：設定「新增資料時，應放在最前面」時，新擷取的頁面會建立在指定資料夾的最後面。


### [Scrapbook X 1.12.0a50](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a50.xpi)
- 更動：「計算資料容量」對話視窗刪除非錯誤項目時會跳出確認。
- 更動：現在會在重建索引時顯示刪除舊索引的流程。
- 修正：重建索引時若要刪除的舊索引數量過多，可能導致 Firefox 沒有回應。


### [Scrapbook X 1.12.0a49](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a49.xpi)
- 新增：現在可用 Ctrl+W 關閉「管理擷取資料」對話視窗。
- 修正：從「管理擷取資料」對話視窗開啟「多重 ScrapBoook 管理員」並修改項目，可能在確定送出時出錯。
- 修正：某些情況下，改動多重 ScrapBoook 下拉列表或「多重 ScrapBoook 管理員」的項目後，主視窗側欄標題及多重 ScrapBoook 下拉列表有異常行為或無法正常更新。


### [Scrapbook X 1.12.0a48](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a48.xpi)
- 更動：擷取選取範圍現在支援多個選取範圍。
- 更動：改善「更新擷取資料」對話視窗的標題及訊息。
- 更動：改善「擷取細節」對話視窗的界面。
- 修正：重新擷取導致標題空白。
- 修正：滑鼠中鍵點擊工具列按鈕選單的選項時，會開啟「管理擷取資料」視窗。
- 新增：現在可按住 Shift 或 Ctrl 將新資料項建立在目前選取項的子層。「選取資料夾」對話視窗則一律將新資料夾建立於子層。
- 更動：設定「新增資料時，應放在最前面」時，新資料項會建立在目前選取項的上面。
- 更動：移除「擷取細節」對話視窗中的「新增資料夾」按鈕。
- 修正：有時「選取資料夾」對話視窗雖勾選了「主資料夾」，新資料夾的建立位置仍是相對於之前選取的資料夾。


### [Scrapbook X 1.12.0a47](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a47.xpi)
- 修正：由傳統 `<frame>` 組成的頁面無法正確擷取。
- 修正：由 XML + XSLT 製成的頁面有時無法正確擷取為 HTML。
- 修正：若頁面含有 `<pre>` 或相似標籤，擷取選取範圍會得到異常結果。
- 修正：複製資料項導致未支援的屬性遺失。
- 更動：增加擷取選項「頁框」以決定是否下載頁框。
- 更動：調整資料樹的右鍵選單，尤其是選取多個資料項時。
- 更動：排序對話視窗增加「依型態分組」的選項。
- 更動：筆記頁面現在會於排序時自成一組。
- 更動：「擷取細節」及「匯入/匯出」對話視窗的選項現在會維持。
- 更動：部分選項不再以偏好設定的方式維持。
- 更動：優化內部程式碼。


### [Scrapbook X 1.12.0a46](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a46.xpi)
- 修正：合併精靈在預覽頁面按下上一頁後無法正常運作。
- 更動：調整合併精靈輸出的 HTML 的 "position" 樣式屬性設定。
- 更動：「將資料列表匯出為 HTML」匯出之搜尋頁面的腳本現在會儲存到 `tree/search.js`。
- 更動：優化內部程式碼。


### [Scrapbook X 1.12.0a45](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a45.xpi)
- 修正：全文搜尋結果的關鍵字詞不會上色。


### [Scrapbook X 1.12.0a44](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a44.xpi)
- 修正：勾選「重組樣式表」時，HTML 元素的樣式值會在擷取網頁時遺失。


### [Scrapbook X 1.12.0a43](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a43.xpi)
- 更動：解決 Firefox >= 36.0 在擷取時無法下載檔案的相容性問題。


### [Scrapbook X 1.12.0a42](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a42.xpi)
- 修正：連結擷取或深層擷取程序遇到對 HEAD 請求不傳回 Location 指令而對 GET 請求會傳回的頁面會停住。
- 修正：連結擷取或深層擷取程序有時會擷取到未載入完全的內容。
- 修正：連結擷取或深層擷取程序遇到本地非 HTML 檔案的連結時會停住。
- 修正：連結擷取或深層擷取程序遇到重定向至非 HTML 檔案的連結會擷取到錯誤內容。
- 修正：擷取本地檔案完成時，不會觸動通知。


### [Scrapbook X 1.12.0a41](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a41.xpi)
- 修正：「計筫資料容量」和「匯出匯入管理員」無法正常運作。


### [Scrapbook X 1.12.0a40](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a40.xpi)
- 更動：現在可用 "sort:" 和 "-sort:" 指令排序搜尋結果。
- 更動：「將資料列表匯出為 HTML」匯出之搜尋頁面現在使用跨平台支援性較佳的符號作為項目符號。
- 修正：「將資料列表匯出為 HTML」匯出之搜尋頁面的資料項的路徑若含有特殊字元（如「#」）會導致超連結不正確。
- 更動：「計筫資料容量」現在可以刪除正常的資料項。
- 修正：「計筫資料容量」的項目若無資料目錄，則無法正常刪除。
- 修正：若資料項的 ID 不存在，檢視資料目錄時不再發生錯誤。
- 修正：有時 RDF 資料源檔案不會在更動資料項時更新，直至關閉 Firefox。
- 更動：優化內部程式碼，尤其是提升排序全文搜尋結果的效能。


### [Scrapbook X 1.12.0a39](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a39.xpi)
- 新增：「計筫資料容量」現在也會檢查遺失 index.html 的項目、未存在於資料夾中的項目、以及不具正確 ID 名稱的資料夾。
- 更動：「計筫資料容量」現在可以檢視無效項目的屬性。
- 修正：「計筫資料容量」刪除項目時，不會從資料源中移除。
- 修正：「計筫資料容量」開啟的「屬性」視窗如有更改資料會在儲存時出錯。
- 修正：「計筫資料容量」有些項目的圖示無法正常顯示。
- 更動：「將資料列表匯出為 HTML」匯出資料的樣式表從 `tree/output.css` 更名為 `tree/index.css`，且每次匯出時都會覆寫。
- 更動：改善「將資料列表匯出為 HTML」的輸出樣式，尤其是分隔線的呈現。
- 新增：「將資料列表匯出為 HTML」匯出頁面現在可使用 `tree/custom.css` 和 `tree/custom.js` 自訂樣式與腳本。
- 更動：自訂的項目屬性現在能匯出了。
- 修正：有篩選搜尋時刪除資料夾，其下的項目無法正常刪除，會成為不屬任何資料夾的資料項，直到關掉篩選搜尋並刪除其他資料項後才會清除。（自此版開始，舊版未正常刪除的資料項可用「計算資料容量」檢測及刪除）
- 修正：在 Firefox < 11.0 版本，HTML 編輯器的「插入或編輯原始碼」可能會取到錯誤的程式碼範圍。
- 修正：在某些舊版 Firefox ，載入頁面時的初始化設定會出錯。
- 更動：優化內部程式碼，尤其是提升刪除資料項目的效能。


### [Scrapbook X 1.12.0a38](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a38.xpi)
- 修正：篩選搜尋「所有欄位」無法正確運作。
- 更動：搜尋的 "type:" 指令現在只比對完全相符的名稱，可填入空白關鍵詞，並使用「或」的組合方式。
- 更動：優化搜尋引擎相關程式碼。


### [Scrapbook X 1.12.0a37](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a37.xpi)
- 新增：「將資料列表匯出為 HTML」現在會產生一個搜尋頁面。（**刪除 ScrapBook 目錄下的 tree/output.css 以完整更新**）
- 更動：擴充全文搜尋及篩選搜尋的語法（以下方括號僅作為說明用）：
  - `[id:]` 、 `[type:]` 、 `[title:]` 、 `[comment:]` 、 `[content:]` 、 `[source:]` 、 `[create:]` 、 `[modify:]` 為篩選指令，後面接關鍵詞，表示搜尋該條件；另可用 `[re:]` 、 `[mc:]` 指令切換後續所有條件的型態。
  - 指令或關鍵詞前加上負號表示排除該條件或關閉該型態設定。例如 `[-blog]` 、 `[-comment:author]` 、 `[mc: FBI CIA -mc: information]` 。
  - 關鍵詞如包含空白字元，可用一對半形雙引號括住；若其中有半形雙引號，可用兩個表示。例如 `["a ""funny"" story"]` 。
  - 時間格式為 0-14 個數字，後面接負號（可選），後面接 0-14 個數字。例如 `[create:2014-2015]` 表示 20140000000000 到 20150000000000 ， `[create:-201309]` 表示 00000000000000 到 20130900000000 ， `[modify:20110825]` 表示 20110825000000 到 99999999999999 。
  - 移除「依擷取日期檢視」功能，可用 `[id:]`、`[create:]`、`[modify:]` 取代。
  - 全形空白現在也視作關鍵詞分隔。
- 更動：資料夾路徑的分隔字元改成另一個較醒目的字元。
- 更動：含有規則運算式的關鍵詞現在也會在全文搜尋結果標示出來。
- 更動：全文搜尋標示使用更醒目的顏色。
- 修正：當快取資料檔很小時，全文搜尋結果總是開啟在新分頁。
- 修正：更改某些偏好設定不會立即生效，直到重新啟動 Firefox。例如「操作下列項目時，以分頁開啟」的設定。
- 更動：稍微優化程式碼。


### [Scrapbook X 1.12.0a36](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a36.xpi)
- 新增：「文件屬性」對話視窗現在會顯示文件的資料夾路徑。
- 修正：在自訂工具列視窗中 ScrapBook 工具列按鈕的標示名稱遺失了。
- 修正：未安裝 ScrapBook 工具列按鈕時，編輯工具列在儲存後將成為無法操作的狀態。
- 修正：連結標記有時不會套用到框架頁。
- 修正：DOM 擦子的幫助說明在某些頁面會呈現為不正常的大小。
- 修正：如先前使用了無效的路徑導致出錯，將無法更改 ScrapBook 目錄的路徑，直到重新啟動 Firefox。
- 修正：修正自訂標示對話視窗中在使用者界面及資料數值方面的一些潛在問題。
- 修正：內建模版在第一次使用時可能無法正常作用。
- 更動：資料夾路徑現在會以更不易混淆的分隔字元分隔。
- 更動：改善「將資料列表匯出為 HTML」的輸出。


### [Scrapbook X 1.12.0a35](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a35.xpi)
- 新增：增加進階選項「瀏覽擷取過的頁面時，顯示提醒視窗」。
- 更動：強化 HTML 編輯器，右鍵選單新增編輯指令列表，並更動部分快捷鍵使之更有條理：
  - 增加「左右對齊」快捷鍵 Alt+/ 
  - 增加「建立此頁面的備份」快捷鍵 Ctrl+Shift+B，取消「插入檔案或子頁面」對話框的相關功能。
  - 「清除格式」由 Ctrl+K 改為 Ctrl+M
  - 「清除連結」由 Ctrl+Shift+K 改為 Ctrl+N
  - 「放大字級」由 Alt+↑ 改為 Ctrl+↑
  - 「縮小字級」由 Alt+↓ 改為 Ctrl+↓
  - 「切換上標」由 Alt+K 改為 Ctrl+K
  - 「切換下標」由 Alt+J 改為 Ctrl+J
  - 「插入連結或內部連結」由 Ctrl+L 改為 Ctrl+Shift+L
  - 「插入檔案或子頁面」由 Alt+I 改為 Ctrl+Shift+F
  - 「插入水平線」由 Alt+H 改為 Ctrl+Shift+H
  - 「插入日期」由 Alt+D 改為 Ctrl+Shift+D
- 更動：強化 DOM 擦子 (原 DOM Eraser)。
  - 增加幫助 (help) 選單，會在開啟時顯示，可用快捷鍵 'h' 切換。
  - 增加上色 (colorize) 指令，可用快捷鍵 'c' 操作。
  - 白底黑字 (black on white) 指令現在也會作用在選取元素的子元素。
  - 改善使用者界面，尤其是提示文字的樣式和選取框架的操作。
- 更動：自由註解改版，允許輸入 HTML 內容，改善樣式，且不需 ScrapBook 內部樣式表即可正常顯示。
- 更動：調整合併頁面和合併檢視的輸出，修正一些可能的漏洞，並使之不需 ScrapBook 內部樣式表即可正常顯示。
- 更動：取消原來的狀態列選單，整合到工具列按鈕的下拉選單中。
- 更動：改善主選單按鈕、工具選單按鈕、右鍵選單、編輯工具列按鈕的提示文字和使用者界面。
- 更動：提醒框的樣式改為 ScrapBook 1.4.0 開始採用的樣式。
- 更動：修改一般設定選項不再需要重新啟動 Firefox 瀏覽器。
- 修正：HTML 特殊字元 (&, ", ') 和連續的空格在某些時候可能無法正常呈現，如合併頁面、合併檢視、輸出 HTML 資料列表、及用 HTML 編輯器插入連結或檔案時。


### [Scrapbook X 1.12.0a34](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a34.xpi)
- 修正：建立或修改行內註腳或 HTML 註解時，若取消輸入，會增加多餘的還原歷史。
- 修正：關閉編輯工具列後，部分編輯功能並未停止運作。
- 更動：由多個 HTML 元素組成的標示或行內註腳現在會整個作為獨立的編輯單位。
- 更動：程式碼微優化。


### [Scrapbook X 1.12.0a33](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a33.xpi)
- 修正：多重擷取若遇 URL 和前一項僅有 hash 不同，會造成作業停滯。
- 修正：擷取多個 URL（多重擷取和深層擷取）會發生指令錯誤。
- 修正：網頁的框架頁沒有 body 元素時會造成擷取錯誤。
- 修正：頁面儲存為非 UTF-8 編碼時，不支援的字元現在會以 HTML 實體跳脫，而不會造成儲存錯誤或不完全。
- 更動：程式碼微優化。


### [Scrapbook X 1.12.0a32](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a32.xpi)
- 修正：「管理擷取資料」視窗在開啟及關閉合併或匯出精靈時一些違反直覺的反應。
- 更動：程式碼微優化。


### [Scrapbook X 1.12.0a31](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a31.xpi)
- 修正：勾選「重建樣式表」時不再留下樣式表的 &lt;link> 標籤。


### [Scrapbook X 1.12.0a30](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a30.xpi)
- 新增：增加擷取選項「字體」以決定是否下載內嵌的字體。
- 更動：擷取選項「圖片」及「多媒體」改為在不勾選時使用空的圖片／多媒體。新增「不擷取者以連往原址的方式調用」選項，勾選即為舊版的效果（連到原址調用圖片／多媒體）。
- 更動：擷取頁面時去除多數不被使用的樣式。
- 更動：不再下載 og:media 之類 meta 定義的資源。
- 更動：取消 Alt+Q 和 Alt+A 快捷鍵。
- 更動：調整部分語系文字。
- 修正：手動匯出 HTML 資料列表後，不會再自動匯出，除非有新的資料更動。


### [Scrapbook X 1.12.0a29](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a29.xpi)
- 修正：非 UTF-8 編碼的 %xx%xx 形式 URL 會導致擷取錯誤。


### [Scrapbook X 1.12.0a28](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a28.xpi)
- 修正：當使用者檢視了鎖定的筆記頁面，之後瀏覽筆記頁面都不會自動進入編輯模式。


### [Scrapbook X 1.12.0a27](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a27.xpi)
- 更動：現在在所有支援的 Firefox 版本，狀態列選單皆可從工具列圖示及狀態列叫出。
- 更動：狀態列選單移除「站台地圖」及「開啟原始網址」按鈕。
- 更動：「筆記頁面自動進入編輯模式」智能加強。
- 更動：調整筆記頁面的預設模板，現在會自動帶入預設標題。（**刪除 ScrapBook 目錄下的 notex_template.html 以更新之**）
- 更動：全文搜尋、匯入匯出管理員、計算資料容量等界面現在可自訂欄位順序。
- 更動：全文搜尋結果現在可以排序了。
- 更動：全文搜尋結果增加 ID 欄位。
- 更動：簡化全文搜尋的查詢 URI。
- 更動：調整語言包。
- 修正：現在可正常使用快捷鍵 Alt+Q 標記和 Alt+A 建立自由註解。
- 修正：狀態列選單按鈕有時會處於不正常的狀態。
- 修正：有些界面初次排序的結果不正確。
- 修正：全文搜尋結果在操作時可能會產生腳本錯誤。


### [Scrapbook X 1.12.0a26](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a26.xpi)

- 新增：增加進階設定「更動資料時，自動將資料匯出為 HTML」。
- 更動：擷取選項「純文字檔擷取為 HTML」改為「擷取為 HTML」，可將更多種檔案擷取為 HTML，例如圖片或用 XSLT 轉為 HTML 的 XML 頁面。
- 更動：取消舊的「列表模式」，現在「列表模式」可讓擷取資料管理員列出所有非資料夾的資料項。
- 更動：全文搜尋現在會將書籤、非純文字檔案、及未指定編碼的純文字檔案納入索引。
- 更動：「計算資料容量」現在會檢查遺失或多餘的資料夾。
- 更動：編輯器的設定值不再以偏好設定的方式儲存。
- 更動：調整筆記頁面的預設模板，更適合行動裝置瀏覽。（**刪除 ScrapBook 目錄下的 notex_template.html 以更新之**）
- 更動：改善側欄操作界面。
- 更動：改善「將資料列表匯出為 HTML」的瀏覽效果（**刪除 ScrapBook 目錄下的 tree/output.css 以完整更新之**）。
- 修正：多重擷取列表中的某頁面若與上一頁面只有 hash 不同，會造成擷取作業停住不動。
- 修正：框架頁含某些特殊網址會導致擷取錯誤。
- 修正：「選取資料夾」對話視窗中的「開新資料夾」無法正常運作。
- 修正：匯出資料夾的資料項目若缺乏完整的資料夾定義值，會導致匯入匯出管理員出錯。
- 修正：修正某些語系檔中遺失的內容。
- 修正：更換 HTML 編輯器插入日期的函數庫，以避免和其他套件衝突的可能。


### [Scrapbook X 1.12.0a25](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a25.xpi)

- 更動：匯出管理員外部資料夾項目的資料夾路徑現在會以 "/" 分隔。
- 修正：將檔案拖曳入 ScrapBook 擷取時，檔名總是 "untitled.dat"。


### [Scrapbook X 1.12.0a24](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a24.xpi)

- 修正：加回部分刪除的語系實體並修正數個錯誤的函數，以提高與附加元件的相容性。
- 修正：頁框含有錯誤 URL 導致擷取異常中止。
- 更動：將變更記錄檔案 RELEASE.txt 加回主程式打包中，以便追蹤。


### [Scrapbook X 1.12.0a23](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a23.xpi)

- 新增：中鍵點擊橡皮擦工具，可刪除選取區之中的所有標示。
- 更動：下載連結預設支援更多檔案格式，如 .aac .ogg .mp4 .flv .tar .7z 等等。
- 修正：「移除所有 XXX 標籤」無法完全移除指定的標籤。
- 修正：支援擷取 &lt;applet> 連結的 applet 檔案。
- 修正：調整部分語系文字。


### [Scrapbook X 1.12.0a22](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a22.xpi)

- 更動：過濾搜尋的規則運算式格式錯誤時會顯示錯誤訊息。
- 修正：舊版本未將 README.txt 加入打包檔。


### [Scrapbook X 1.12.0a21](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a21.xpi)

- 更動：新增資料物件時，會放置在較符合直覺的地方，並調整操作界面的反應。
- 更動：錨定於內文中的自由註解會放在更合適的位置。
- 修正：選擇子資料夾中的圖示作為資料圖示時，會造成路徑錯誤。
- 修正：以填寫的標題作為合併頁面的標題。
- 修正：「必須關閉此視窗才能變更存放資料夾」無法正確顯示視窗標題。
- 修正：全文搜尋結果的「資料夾」與「檔案欄位」之間的分界無法調整。
- 修正：自由註解不再插入空行字元，造成刪除自由註解也無法還原的原始碼永久更動。
- 修正：有時錨定於內文中的自由註解儲存後再讀取會發生錯位。


### [Scrapbook X 1.12.0a20](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a20.xpi)

- 修正：儲存頁面或檔案時，有時會發生無法存取的錯誤，並且導致原始檔被刪除。
- 修正：刪除資料時，如發生錯誤，會回報發生錯誤而無法刪除的確切檔名。


### [Scrapbook X 1.12.0a19](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a19.xpi)

- 更動：筆記頁面模板現在可用 &lt;%DATA_DIR%> 在建立筆記頁面時自動填入資料主目錄的相對路徑。
- 更動：HTML 編輯器插入原始碼的容器標籤欄位現在可選取及複製內容。
- 更動：稍微優化「匯出 HTML 資料列表」的輸出。
- 更動：增加 README.txt 簡介。
- 修正：筆記頁面模板的 &lt;%SCRAPBOOK_DIR%> 在插入子頁面時路徑錯誤。
- 修正：HTML 編輯器插入原始碼在選取範圍恰好是一 HTML 標籤的全部內容時，有時會導致標籤消失。
- 修正：HTML 編輯器插入原始碼有時會擴展到不適當的 HTML 標籤（如 TR），造成插入結果異常。


### [Scrapbook X 1.12.0a18](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a18.xpi)

- 更動：從原始碼中刪除 README 及版本歷史文件檔（移至 wiki）。
- 更動：HTML 編輯器插入原始碼的編輯欄位改為等寬字體。
- 修正：HTML 編輯器插入原始碼在取消後，選取範圍順序異常。
- 修正：無法正常刪除過久的 rdf 備份檔案。


### [Scrapbook X 1.12.0a17](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a17.xpi)

- 更動：HTML 編輯器的插入原始碼現在會將可編輯的前後原始碼片段顯示為藍色。
- 修正：HTML 編輯器的插入原始碼在選取範圍恰好在一 HTML 元素末端時會取到不正確的片段。


### [Scrapbook X 1.12.0a16](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a16.xpi)

- 更動：改善資料夾合併檢視功能，各資料項會依內容調整高度。
- 更動：調整 HTML 編輯器插入原始碼功能，現在只編輯選取範圍，但顯示出重要的前後片段供參考及修改。
- 更動：HTML 編輯器的 Ctrl+Alt+7 改成設定為 div 區塊。
- 更動：HTML 編輯器的 Alt+I 可將目前頁面備份為歷史子頁面，放置於目前頁面的同一目錄下，歷史子頁面無法編輯，也不會納入全文搜尋。
- 更動：「匯出資料夾」偏好設定移至匯入匯出管理員中。
- 更動：不再於匯出時自動修改資料內容，而是在匯入時可選擇是否將資料轉換為最新版本格式。
- 更動：匯出資料列表現在會把顯示分隔線的標題了。
- 更動：匯出資料列表現在會把書籤開啟於新視窗。
- 更動：匯出資料列表現在會附上資料的原始網址。


### [Scrapbook X 1.12.0a15](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a15.xpi)

- 修正：形如 "//some.url" 的相對 URL 路徑無法正確解析。
- 修正：建立自由註解時會產生錯誤訊息。


### [Scrapbook X 1.12.0a14](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a14.xpi)

- 修正：頁面的 meta refresh 含有某些常見字元時深層擷取、文件合併無法正常運作。
- 修正：全文搜尋結果項位於資料的子目錄或檔名含有特殊字元時無法正常開啟。


### [Scrapbook X 1.12.0a13](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a13.xpi)

- 更動：URL 相同而雜湊值不同的檔案不再重複擷取。
- 更動：擷取頁面時保留原始檔名的大小寫。
- 更動：擷取頁面時保留保留更多原始檔名的特殊字元。
- 更動：多層擷取時，未指定標題的頁面將以其檔案名稱作為站台導覽的標題，而不再顯示為空白。
- 更動：插入子頁面時，若檔名含有不允許的字元，將自動修正為可用字元，而不再提示錯誤。
- 更動：文件合併之輸出標題不再截短。
- 修正：資料標題含有特殊字元會導致文件合併之輸出異常。


### [Scrapbook X 1.12.0a12](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a12.xpi)

- 新增：偏好設定增加新選項，允許匯出資料夾項目，可完整保存及重建資料（注意：必須以同樣順序匯入，否則可能會錯亂）。
- 新增：載入 ScrapBook 頁面時會自動偵測檔案狀態並動態更新資料項目的建立時間和修改時間。
- 新增：筆記頁面模板可用 &lt;%NOTE_TITLE%> 或 &lt;%SCRAPBOOK_DIR%> 在建立筆記頁面時自動填入標題或 ScrapBook 目錄的相對連結（刪除 ScrapBook 目錄下的 notex_template.html 以更新該檔案）。
- 新增：增加 data-sb-obj="title" 及 data-sb-obj="title-obj"，筆記頁面存檔時會自動將後者的值（如無則取頁面標題）填入前者中。
- 更動：加大插入原始碼文字區域中的文字。
- 修正：資料項目如未設定圖示，匯入時可能呈現為異常圖示。
- 修正：插入子頁面發生錯誤時仍會產生超連結。


### [Scrapbook X 1.12.0a11](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a11.xpi)

- 新增：資料項目增加建立時間、修改時間屬性（資料於匯出時會自動補上這些屬性，將舊資料匯出再匯入即可產生這些欄位）。
- 新增：管理擷取資料可列出更多資料屬性。
- 新增：編輯工具列或資訊工具列的資料項目圖示可點擊，會連入目前頁面的所屬目錄，方便檢視相關檔案。
- 更動：插入檔案會自動填入目前選取的文字作為建立子頁面的參考名稱。
- 更動：插入連結及插入檔案會自動記憶最後填入的格式。
- 修正：選取多個資料夾及資料項目時，無法正常拖曳移動。
- 修正：子頁面若指定了無效的檔名，會拒絕建立並提示錯誤訊息。
- 修正：某些子頁面檔名會導致生成的超連結無法連上。


### [Scrapbook X 1.12.0a10](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a10.xpi)

- 更動：全文搜尋現在會提示錯誤及中止的原因。
- 修正：全文搜尋關鍵詞含有某些特殊字元會造成錯誤。
- 修正：多重擷取本地檔案時異常中止。


### [Scrapbook X 1.12.0a9](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a9.xpi)

- 新增：HTML 編輯器插入檔案功能現在也可用於建立子頁面。
- 新增：HTML 編輯器增加插入水平線功能 Alt+H。
- 新增：HTML 編輯器增加插入核取方塊（已勾選）功能 Ctrl(+Alt)+Shift+C。
- 更動：HTML 編輯器取消 Alt+Z，改為 Ctrl+Alt+0 - Ctrl+Alt+9，分別對應 10 種不同的包裹器。
- 更動：插入包裹器時如未選取內容，會自動填入 {THIS} 佔位。
- 更動：多重擷取的 HTTP 狀態顯示更精確的訊息。
- 更動：偏好設定視窗現在可自由調整大小。
- 修正：部分錯誤的 HTTP 狀態被視作正常。
- 修正：擷取連結圖片並非儲存為檔案型態。


### [Scrapbook X 1.12.0a8](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a8.xpi)

- 修正：擷取選擇區域含有頁框時無法正常擷取。


### [Scrapbook X 1.12.0a7](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a7.xpi)

- 更動：改善輸出 HTML 資料列表的樣式（須手動移除 tree/output.css 再重新匯出資料列表）。
- 更動：輸出 HTML 資料列表增加展開及收合所有資料夾的功能。
- 更動：輸出 HTML 資料列表為頁框格式時，可在載入及切換頁面時自動更新標題。
- 更動：改善合併頁面的樣式。
- 修正：輸出 HTML 資料列表為頁框格式時，某些瀏覽器會在切換頁面時重新載入。
- 修正：index.html 用 meta refresh 指向其他頁面時，合併頁面使其內容空白。
- 修正：meta refresh 指向含非 ASCII 檔名的本機檔案時，深層擷取的程序會停住不動。
- 修正：瀏覽未指定圖示的 ScrapBook 頁面時，分頁頁籤未使用預設圖示。
- 修正：瀏覽 ScrapBook 頁面時，分頁頁籤經常無法套用其標題及圖示。


### [Scrapbook X 1.12.0a6](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a6.xpi)

- 修正：全文搜尋無法運作。


### [Scrapbook X 1.12.0a5](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a5.xpi)

- 更動：重新設計鎖定功能，現在可鎖定網頁、檔案、筆記頁面，鎖定的項目無法編輯與儲存。
- 更動：調整 ScrapBook 訊息視窗的樣式及標題。
- 更動：一般頁面也可以像檔案一樣在 index.html 用 meta refresh 指向實際的 HTML 頁面。
- 修正：關閉編輯工具列後，HTML 編輯器及快捷鍵仍持續作用。
- 修正：填寫表單內容時，按鍵 1-8 沒有作用。
- 修正：更新資料屬性後，編輯工具列未更新。
- 修正：HTML 編輯器的儲存指令現在可在編輯非 ScrapBook 頁面時擷取頁面。
- 修正：HTML 編輯器的插入連結指令在編輯非 ScrapBook 頁面時不再允許插入內部連結。
- 修正：含有非 ASCII 檔名的純文字檔無法建立全文搜尋索引。
- 修正：含有非 ASCII 檔名的檔案在無法使用後無法正常移除全文搜尋索引。
- 修正：index.html 的 meta refresh 指向子目錄時，無法正常建立全文搜尋索引。


### [Scrapbook X 1.12.0a4](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a4.xpi)

- 修正：子目錄中的 html 頁面附加內部連結路徑錯誤。
- 修正：不再允許非 ScrapBook 目錄下的頁面插入內部連結或檔案。
- 修正：非處於目前 ScrapBook 路徑下的某些 URI 被誤判為處於 ScrapBook 路徑下。
- 修正：某些非資料項目主頁的 URI 路徑被誤判為主頁。


### [Scrapbook X 1.12.0a3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a3.xpi)

- 修正：「編輯後擷取」時編輯工具列會發生初始化錯誤。


### [Scrapbook X 1.12.0a2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a2.xpi)

- 更動：DOMEraser 增加 Shift+Enter 及 Shift+Space 兩組快捷鍵，用於分離選取元素。
- 更動：現在可以重新指定資料的編碼字集。（注意：資料檔案本身的編碼不會因此改動。此設定主要用於全文搜尋索引的編碼判斷，更改後須重新建立快取）
- 修正：一些不可編輯的 URI 被誤判為可編輯。
- 修正：「附加元件功能」選單無法作用。
- 修正：改善對 ScrapBook 附加元件的相容性。


### [Scrapbook X 1.12.0a](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.12.0a.xpi)

- 新增：擷取選項「重組樣式表」。
- 新增：編輯工具「附加內部連結」。
- 新增：編輯工具「添增 HTML 註解」。
- 新增：編輯工具「DOMEraser」增加快捷鍵指令。
- 新增：編輯工具「HTML 編輯器」。
- 新增：建立筆記頁面。
- 新增：複製資料項目（會逐秒調整 ID 以避免重覆）。
- 更動：影像檔案擷取時比照一般檔案處理。
- 更動：標示工具不再支援按鈕模式，並增加自訂數量至 8 個。
- 更動：筆記現在會輸出為 HTML5 語法。
- 修正：多層擷取之非主頁無法正常重新擷取。
- 修正：網站導覽有時會顯示為空白。
- 修正：子目錄中的 html 頁面其「首頁」及「網站導覽」無法正常連結。
- 修正：子目錄中的 html 頁面無法正常儲存頁面。
- 修正：子目錄中的 html 頁面無法正常附加檔案。
- 修正：編輯工具列的多個細部異常。


### [Scrapbook X 1.11.14](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.14.xpi)

- 更新：調整 &lt;html> 和 &lt;head> 之間及 &lt;/html> 後的換行字元。
- 修正：匯入匯出管員的拖曳功能無法正常運作。


### [Scrapbook X 1.11.13](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.13.xpi)

- 更新：離開頁面時的儲存確認改為離開確認，且對所有 ScrapBook 更動過卻未儲存的分頁都有作用了。
- 修正：內部程式碼微調。


### [Scrapbook X 1.11.12](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.12.xpi)

- 修正：許多偏好設定更改後不會立即生效。
- 修正：內部程式碼微調。


### [Scrapbook X 1.11.11](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.11.xpi)

- 修正：儲存頁面不再永久存入暫時性的樣式。
- 修正：頁面移到其他視窗後編輯無法復原。
- 修正：一些復原歷史不正常記錄的小問題。


### [Scrapbook X 1.11.10](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.10.xpi)

- 更新：文件屬性現在也會計算資料夾的數目。
- 更新：插入檔案連結加上檔名作為懸停標題。
- 更新：多重擷取的分隔字元由 ";" 改為 "  " (2 個半形空白)。
- 修正：合併頁面不會被加入全文搜尋索引。
- 修正：改善數個錯誤或不良的界面文字與翻譯。


### [Scrapbook X 1.11.9](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.9.xpi)

- 修正：無法更新全文搜尋快取。


### [Scrapbook X 1.11.8](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.8.xpi)

- 新增：匯出資料列表為頁框格式時，網址會提供一個搜尋鍵值，以明確指向目前檢視的頁面。
- 更新：匯出資料列表現在使用最新版本的 HTML 格式。
- 更新：擷取頁面在未指定編碼時自動產生的 meta 標籤改為最新版本。
- 修正：資料標題中的的 HTML 實體在匯出資料列表時呈現為解碼狀態。


### [Scrapbook X 1.11.7](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.7.xpi)

- 更新：優化內部程式碼，提高執行效率。
- 修正：資料列表有時無法正確更新。
- 修正：偏好設定有時無法正常運作。
- 修正：調整幾個翻譯。


### [Scrapbook X 1.11.6](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.6.xpi)

- 修正：有時在重新擷取頁面後，網站導覽開啟為空白。
- 修正：多重擷取與深層擷取的標題欄位現在能正常顯示了。


### [Scrapbook X 1.11.5](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.5.xpi)

- 修正：更改資料屬性後，有時會在重開 Firefox 後回復原狀。
- 修正：於 Firefox &lt; 3.6 版本的背景圖片樣式輸出不正確。
- 修正：於 Firefox &lt; 3.6 版本產生的 HTML 刪除多餘的換行字元。


### [Scrapbook X 1.11.4](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.4.xpi)

- 更新：翻譯系統訊息，修正數個翻譯。
- 更新：若頁面 A 重新導向至 B，多層擷取下載的頁面名稱將為 B (而不是 A)。
- 更新：合併精靈現在產生更精確的 HTML 及樣式輸出。
- 更新：內部程式碼優化。
- 修正：合併頁面有時在重新啟動 Firefox 後會變成普通頁面。
- 修正：標示有時會套用在錯誤的範圍。
- 修正：用 meta tag 重導向的頁面無法正確重建連結（未將連結改寫為指向下載的頁面）。
- 修正：頁面標題含有 "-->" 造成合併頁面輸出異常。


### [Scrapbook X 1.11.3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.3.xpi)

- 更新：擴大相容性支援至 Firefox 3.0 版本。


### [Scrapbook X 1.11.2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.2.xpi)

- 更新：擴大相容性支援至 Firefox 4.0 版本。
- 修正：編輯模式下快捷鍵 5 和 6 無法作用。
- 修正：「編輯後擷取」下自由註解不會在擷取前自動儲存。
- 修正：調整 zh-CN 語言包的部分內容。


### [Scrapbook X 1.11.1](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.1.xpi)

- 修正：外連樣式表的 media 屬性在擷取時被忽略。


### [Scrapbook X 1.11.0](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.11.0.xpi)

- 新增：增加「多媒體」選項，勾選時才會儲存多媒體（object, embed, audio, vedio）。
- 新增：擷取頁面以原始編碼儲存。
- 新增：擷取純文字檔案為 HTML 頁面。
- 新增：全文搜尋可找到純文字檔案（必須已知編碼）。
- 更新：改善擷取設定的界面。
- 更新：可記錄及檢視檔案的編碼。
- 更新：全文搜尋可更精準地處理相關框架頁。
- 修正：多層擷取的編碼設定無效。


### [Scrapbook X 1.10.7](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.7.xpi)

- 修正：頁面名稱含非 ASCII 檔名會導致深層擷取於重建連結時停住不動。


### [Scrapbook X 1.10.6](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.6.xpi)

- 更新：全文搜尋現在會排除分隔線。
- 更新：刪除匯出資料夾的資料現在也預設選擇「否」。
- 更新：深層擷取的頁面名稱改回 page_002, page_002_1, ... ，而不是 page_002, page_1_002, ...（取消 1.6.1 之更動）
- 修正：全文搜尋指定的排除關鍵字（如 -"關鍵字"）有時無法正確運作。


### [Scrapbook X 1.10.5](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.5.xpi)

- 修正：使用 chrome:// 連結的資源可能無法正確擷取。
- 修正：CSS 中的 url 若指向無法下載的網址，可能無法正確改寫。
- 修正：合併頁面後樣式遺失。
- 修正：合併頁面後頁面 body 元素中設定的樣式被忽略。
- 修正：合併頁面後 CSS 中使用絕對路徑的 url 會被改寫成錯誤位址。
- 修正：合併頁面後檔案型態的資料只是連結到舊檔案而未真的複製到新的資料夾中。
- 修正：zh-TW 語言包的 HTML 樣版說明 (templateHelp.html) 遺失。


### [Scrapbook X 1.10.4](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.4.xpi)

- 修正標示樣式無法設為空值的問題。


### [Scrapbook X 1.10.3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.3.xpi)

- 合併的頁面現在輸出最新版本的 HTML doctype （修正一些瀏覽器顯示問題）
- 增加自訂快捷鍵的功能。
- 程式碼優化。


### [Scrapbook X 1.10.2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.2.xpi)

- 修正儲存頁面時發生錯誤的問題。


### [Scrapbook X 1.10.1](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.1.xpi)

- 修正多重擷取「某目錄下所有的 HTML 檔」偵測錯誤的問題。
- HTML 標籤中的 Meta refresh 支援改寫連結位址，使之在擷取後能指向原始 URL。
- 內部程式碼優化。


### [Scrapbook X 1.10.0](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.10.0.xpi)

- 重新基於 ScrapBook Plus 1.9.23.40 版本開發，ScrapBook X 1.6.1 以來的更動仍保留著。
- 重新整合 ScrapBook 1.3.3.7 (ScrapBook Plus 基底版本) 之後版本的部分特性：
  - 移除「附加元件功能」選單。
  - 移除「套件首頁」。
  - 移除「預設瀏覽程式」選項。
- 修正部分語言套件。
- 修正選取多個項目刪除有時不會跳出確認訊息的問題。
- 刪除確認現在預設選擇「否」。


### [Scrapbook X 1.7.4](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.7.4.xpi)

- 修正相容的最低 Firefox 版本


### [Scrapbook X 1.7.3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.7.3.xpi)

- 修正：頁面檔名含非 ASCII 字元時會導致深層擷取於重建連結時停住不動。


### [Scrapbook X 1.7.2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.7.2.xpi)

- 修正更多語言包的錯誤。


### [Scrapbook X 1.7.1](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.7.1.xpi)

- 修正錯誤的語言包，並移除不必要的檔案。


### [Scrapbook X 1.7.0](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.7.0.xpi)

基本：
- 偏好設定從原先的 "scrapbook" 移動至 "extensions.scrapbook" 空間，以符合 Firefox 標準。
- 更新部分附加元件資訊。
- 增加數種語言的翻譯。

主要改變：
- 重新調整數個擷取選項：
  - 「圖片」：未勾選時，以內嵌方式連結的圖片、音訊、影像等會連結至原始位址（舊版會將這些物件刪除）。
  - 「樣式」：未勾選時，會把全局樣式移除，包括外連樣式表與內置樣式表，但不會移除元素的行內樣式（舊版也會移除行內樣式）。
  - 「JavaScript」：未勾選時，所有會觸發 javascript 的屬性值都會移除，如 onclick, onkeydown 等等（舊版只移除少部分）。
- 將擷取、儲存、合併頁面的原始碼改寫減到最小，以避免問題、提升保真性、及增加使用的靈活性。
- 加強對 HTML5 標準的支援。
- 擷取頁面時不再保存表單的目前狀態，以避免隱私問題。

錯誤修正：
- 修正 body、table 等元素上 background、bgcolor、text 等屬性無法正常作用的問題。
- 修正一些錯誤的 CSS 處理，例如含有 "content:" 的及 data URI scheme 的樣式值無法保存的問題。
- 修正某些情況下合併頁面後，有些 CSS 不只套用在屬於原頁面的部分，卻套用到整個合併後的頁面中。
- 深層擷取時，指定要下載的附檔，其連結不會再動態加入下載列表之中。


### [Scrapbook X 1.6.3](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.6.3.xpi)

- 修正擷取本地檔案標題錯誤的問題。
- 修正多重擷取程序完成後無法正常關閉視窗的問題。
- 修正多重擷取的自動偵測選取區連結無法運作的問題。
- 修正文件合併精靈的多個問題：
  - 有時無法正常合併頁面，只會輸出一頁。
  - 自由註解和含有 "position: absolute" 樣式設定的頁面在合併後樣式大亂。
  - 某些頁面中包含的樣式表會造成合併精靈停住不動。
  - 原頁面某些連結到的檔案無法正確加入合併後的頁面中。


### [Scrapbook X 1.6.2](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.6.2.xpi)

- 調整自由註解的處理。現在只在編輯模式下可拖動，只記錄一次更動歷史（進入編輯模式時），在儲存頁面時會自動儲存所有自由註解。
- 更新一個內部元件以提高相容性。


### [Scrapbook X 1.6.1](https://github.com/danny0838/firefox-scrapbook/wiki/files/firefox-scrapbookx-1.6.1.xpi)

錯誤修正：
- 修正框架頁 (frame, iframe) 擷取後順序錯亂及部分框架頁無法正常擷取的問題。
- 修正多層擷取容易卡住停止的問題。
- 修正按一次重新擷取卻跳出一大堆對話框的問題。

強化編輯器：
- 刪除標示及 DOMEraser 功能現在可刪除所有 ScrapBook 的附加標示，包括附加連結、腳註、自由註解等等。
- 修正刪除標示後留下空 span 標籤的問題。
- 修正即使沒有選取文字內容，高亮標示仍標到前段尾或後段頭的問題。

強化復原操作：
- 現在所有 ScrapBook 的增加註記、修改註記、刪除元素等操作都可以復原，也不會要求儲存。（注意：連往其他頁面或把分頁移到其他視窗，操作記錄會遺失而無法復原）
- 現在可以無限復原，不再只有一次。
- 多分頁編輯時，能正確區隔不同分頁的復原操作。

強化檔名支援：
- 現在在擷取資料時會保留中文檔名，且在檔名過長時會自動截除，避免因檔名過長造成問題。

支援多層目錄：
- 每一筆資料下可允許子目錄的存在，計算容量時能正確計入子目錄中的檔案，刪除時也不再發生錯誤。（ScrapBook 擷取資料不會自動建立子目錄，但可以手工編輯加入，方便置入其他多層目錄的網頁資料）

其他：
- 按住 Shift 或 Ctrl 以多選項目時不會再開啟滑鼠點擊到的項目。
- ScrapBook 增加的高亮標示、註腳、自由註解等一切相關元素都加上了 data-sb-obj 屬性，方便用腳本判斷及自動化操作。