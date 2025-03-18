# 多個 Chromedriver

* [開始使用 ChromeDriver](https://developer.chrome.com/docs/chromedriver/get-started?hl=zh-tw)

* 如果 **ChromeDriver 是 全局安裝 的，即安裝在系統的 PATH 環境變數 中，那麼 where chromedriver 列出的路徑會是全局的安裝位置**。

* 如果在**專案中進行了本地安裝（例如使用 npm install chromedriver），並且該專案目錄並沒有將 chromedriver 目錄添加到 PATH 環境變數，那麼這樣的安裝不會出現在 where chromedriver 的結果中。**

* **Katalon Recorder 使用的是全局的 chromedriver**，也就是說，它會依賴你系統中安裝的 WebDriver（通常是 chromedriver.exe）。因此，如果你安裝或更新了 Chrome 或 WebDriver，這會影響到 Katalon Recorder 的運行。


* **where chromedriver** 列出的路徑是基於你的 PATH 環境變數，通常是**全局安裝的位置**。