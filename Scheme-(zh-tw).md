## ScrapBook X 資料結構

* ``<Firefox 設定檔目錄>``：於 Firefox 主選單 > [說明] > [疑難排解資訊] ，點擊「設定檔目錄」旁的 [開啟資料夾] 即可開啟。對於 Windows 下正常安裝的 Firefox，其預設路徑為 ``%AppData%\Mozilla\Firefox\Profiles\<一串很複雜的編號>``。
* ``<ScrapBook 設定檔資料夾>``：位於 ``<Firefox 設定檔目錄>/ScrapBook``。是預設的 ScrapBook 目錄，也記錄一些 ScrapBook 目錄的相關資訊。
* ``<ScrapBook 目錄>``：於 ScrapBook X 側邊欄 > [工具] > [開啟 ScrapBook 目錄] 開啟。記錄目前開啟的 ScrapBook 的所有資料。

### ScrapBook 設定檔資料夾

* ``folders.txt``
* ``multibook.txt``：若設定了多重 ScrapBook，這裡會記錄其他 ScrapBook 目錄的位置。

### ScrapBook 目錄

* ``backup``：存放定期備份的資料，供緊急救援使用。例如 ``scrapbook_20141103.rdf`` 為 ``<ScrapBook 目錄>/scrapbook.rdf`` 在 2014/11/03 的備份檔。
* ``data``：存放擷取資料的目錄，以下每筆資料為一個子資料夾，例如 ID 為 ``20140717230909`` 之資料項所對應的目錄即是 ``<ScrapBook 目錄>/data/20140717230909``。
  * ``index.dat``：此資料項之元資料之副本
    * 使用 ScrapBook 更新資料庫元資料時會同步更新此檔，但使用其他程式編輯此檔時，效果不會反映在 ScrapBook 中。
  * ``index.html``：此資料項之主頁或入口
    * 例如從 ScrapBook 側欄開啟 ID 為 ``20140717230909`` 之資料項即是開啟 ``<ScrapBook 目錄>/data/20140717230909/index.html``。
  * ``index.css``：資料項主頁引用之樣式表
    * ScrapBook 擷取網頁時會重組樣式表（可調整擷取細節取消此做法），將原網頁的所有樣式表整合儲存在這裡。
  * ``sb-file2url.txt``：多層擷取時記錄的對照表，深層重新擷取（工具列按鈕下拉選單 > [重新擷取]）須參照此檔，一般不必修改。
  * ``sb-url2name.txt``：多層擷取時記錄的對照表，深層重新擷取（工具列按鈕下拉選單 > [重新擷取]）須參照此檔，一般不必修改。
  * ``sitemap.xml``：多層擷取時記錄的資料檔，供網站導覽（資訊列 > 網站導覽）使用。
  * ``sitemap.xsl``：``sitemap.xml`` 引用的樣式檔，內容會自動從 ``<ScrapBook 目錄>/sitemap.xsl`` 複製，一般不必修改。
* ``icon``：自訂圖示目錄
  * 設定資料的自訂圖示時可選擇這裡面的檔案，可含子目錄。
* ``tree``：[匯出 HTML 資料列表] 產生的檔案。
  * ``index.html``：[匯出 HTML 資料列表] 產生的目錄頁。
  * ``frame.html``：[匯出 HTML 資料列表] 產生的框架頁（如果有勾選 [使用頁框格式]），開啟時為兩欄，左欄為目錄頁 ``index.html``，右欄為點擊目錄頁項目開啟的頁面。
  * ``output.css``：``index.html``使用的樣式表，可自訂，或刪除令 ScrapBook 自動產生預設內容。
* ``cache.rdf``：全文搜尋快取。
* ``collection.html``：合併檢視時產生的檔案，供瀏覽器檢視用。
* ``combine.css``：合併文件時產生的暫存檔案，由 ``combine.html`` 調用。
* ``combine.html``：合併文件時產生的暫存檔案，供瀏覽器檢視用。
* ``note.html``：筆記於 HTML 預覽時產生的暫存檔案，供瀏覽器檢視用。
* ``note_template.html``：筆記的模版，可自行修改，或刪除令 ScrapBook 自動產生預設內容。
* ``notex_template.html``：筆記頁面的模版，可自行修改，或刪除令 ScrapBook 自動產生預設內容。
* ``scrapbook.rdf``：此 ScrapBook 資料庫的資料列表，記錄每一筆資料及其元資料，如 ID、標題、原始位址等等。
  * 可用外部程式編輯，但宜完全關閉 Firefox 後再編輯及儲存，否則 Firefox 可能也會寫入內容，造成衝突。
* ``sitemap.xsl``：多層擷取後網站導覽所調用的樣式表，可自訂，或刪除令 ScrapBook 自動產生預設內容。
