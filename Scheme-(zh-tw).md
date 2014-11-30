## ScrapBook X 資料結構

* ``<Firefox 設定檔目錄>``：於 Firefox 主選單 > [說明] > [疑難排解資訊] ，點擊「設定檔目錄」旁的 [開啟資料夾] 即可開啟。對於 Windows 下正常安裝的 Firefox，其預設路徑為 ``%AppData%\Mozilla\Firefox\Profiles\<一串很複雜的編號>``。
* ``<ScrapBook 設定檔資料夾>``：位於 ``<Firefox 設定檔目錄>/ScrapBook``。是預設的 ScrapBook 目錄，也記錄一些 ScrapBook 目錄的相關資訊。
* ``<ScrapBook 目錄>``：於 ScrapBook X 側邊欄 > [工具] > [開啟 ScrapBook 目錄] 開啟。記錄目前開啟的 ScrapBook 的所有資料。

### ScrapBook 設定檔資料夾

* ``folders.txt``
* ``multibook.txt``：若設定了多重 ScrapBook，這裡會記錄其他 ScrapBook 目錄的位置。

### ScrapBook 目錄

* ``backup``：存放定期備份的資料，供緊急救援使用。例如 ``scrapbook_20141103.rdf`` 為 ``<ScrapBook 目錄>/scrapbook.rdf`` 在 2014/11/03 的備份檔。
* ``data``：存放擷取資料的目錄。
* ``icon``：存放自訂圖示的目錄，設定自訂圖示時可選擇這裡面的檔案，可含子目錄。
* ``tree``：[匯出 HTML 資料列表] 產生的檔案會放在這裡。
* ``cache.rdf``：全文搜尋快取。
* ``collection.html``：合併檢視時產生的檔案，供瀏覽器檢視用。
* ``combine.css``：合併文件時產生的暫存檔案，由 ``combine.html`` 調用。
* ``combine.html``：合併文件時產生的暫存檔案，供瀏覽器檢視用。
* ``note.html``：筆記於 HTML 預覽時產生的暫存檔案，供瀏覽器檢視用。
* ``note_template.html``：筆記的模版，可自行修改，或刪除令 ScrapBook 自動產生預設內容。
* ``notex_template.html``：筆記頁面的模版，可自行修改，或刪除令 ScrapBook 自動產生預設內容。
* ``scrapbook.rdf``：此 ScrapBook 的資料列表。
* ``sitemap.xsl``：多層擷取後網站導覽所調用的樣式表，可自行修改，或刪除令 ScrapBook 自動產生預設內容。
