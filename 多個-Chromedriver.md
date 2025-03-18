# 多個 Chromedriver

* [開始使用 ChromeDriver](https://developer.chrome.com/docs/chromedriver/get-started?hl=zh-tw)

* 如果 **ChromeDriver 是 全局安裝 的，即安裝在系統的 PATH 環境變數 中，那麼 where chromedriver 列出的路徑會是全局的安裝位置**。

* 如果在**專案中進行了本地安裝（例如使用 npm install chromedriver），並且該專案目錄並沒有將 chromedriver 目錄添加到 PATH 環境變數，那麼這樣的安裝不會出現在 where chromedriver 的結果中。**

* **Katalon Recorder 使用的是全局的 chromedriver**，也就是說，它會依賴你系統中安裝的 WebDriver（通常是 chromedriver.exe）。因此，如果你安裝或更新了 Chrome 或 WebDriver，這會影響到 Katalon Recorder 的運行。


* **where chromedriver** 列出的路徑是基於你的 PATH 環境變數，通常是**全局安裝的位置**。

## 基本的 Web Driver 檢測

使用 python ，用 web driver 開啟 Browser

```
from selenium import webdriver

def open_browser():
    """
    開啟 Chrome 瀏覽器
    """
    try:
        # 選擇瀏覽器驅動程式 (例如 Chrome)
        driver = webdriver.Chrome()

        # 你可以在這裡添加其他操作，例如打開特定網頁
        driver.get("https://www.example.com")

        print("瀏覽器已成功開啟！")

        # 保持瀏覽器開啟，直到手動關閉
        input("按下 Enter 鍵關閉瀏覽器...")

    except Exception as e:
        print(f"開啟瀏覽器時發生錯誤：{e}")

    finally:
        # 確保在任何情況下都關閉瀏覽器
        if 'driver' in locals():
            driver.quit()

if __name__ == "__main__":
    open_browser()
```

## Chromedriver 的位置

一般放在跟 Chrome 相同的位置，比較單純

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/Chrome%E7%9A%84%E4%BD%8D%E7%BD%AE.png?raw=true)