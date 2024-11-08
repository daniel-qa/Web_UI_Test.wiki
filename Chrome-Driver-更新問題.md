# Chrome Driver 更新問題


* 使用 WebDriver 管理器 (例如 webdriver-manager)

如果您經常使用 Selenium 並希望簡化管理 ChromeDriver，您可以使用像 webdriver-manager 這樣的庫來自動下載和管理正確版本的 ChromeDriver。

安裝 webdriver-manager：

```
pip install webdriver-manager
```

然後在程式中使用：

```
from selenium import webdriver
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(ChromeDriverManager().install())
driver.get("https://www.example.com")
```

**這樣，webdriver-manager 會自動下載和安裝與您當前 Chrome 版本匹配的 ChromeDriver。**

## 確認 Selenium 和 ChromeDriver 版本兼容

在某些情況下，可能需要確保您使用的 Selenium 版本與 ChromeDriver 和 Chrome 瀏覽器的版本兼容。您可以通過以下命令更新 Selenium：

```
pip install --upgrade selenium
```

## 小結：

1 . 確認您的 Chrome 版本。
2 . 下載與您的 Chrome 版本匹配的 ChromeDriver。
3 . 更新程式中的 ChromeDriver 路徑或使用 webdriver-manager 自動管理。

這些方法應該能夠解決您在 Chrome 更新後無法使用 Selenium 的問題。


***

* [Chrome 下載](https://googlechromelabs.github.io/chrome-for-testing/)

* [Chrome Driver](https://sites.google.com/chromium.org/driver/downloads)