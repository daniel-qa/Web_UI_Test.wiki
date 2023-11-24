# Selenium 新版的 Locator寫法

```
網頁資料定位函數	說明

find_element(s)(By.ID, “ ”)	使用id屬性值定位
find_element(s)(By.NAME, “ ”)	使用name屬性值定位
find_element(s)(By.LINK_TEXT, “ ”)	使用超連結文字定位
find_element(s)(By.PARTIAL_LINK_TEXT, “ ”)	使用部分超連結文字定位
find_element(s)(By.TAG_NAME, “ ”)	使用標籤名稱定位
find_element(s)(By.CLASS_NAME, “ ”)	使用class屬性值定位
find_element(s)(By.XPATH, “ ”)	使用XPath屬性定位
find_element(s)(By.CSS_SELECTOR, “ ”)	使用CSS選擇器定位
```

* 改寫範例

```
find_element_by_id(
find_element("id",

find_elements_by_id(
find_elements("id",

find_element_by_xpath(
find_element(By.XPATH,

find_element_by_css_selector(
find_element(By.CSS_SELECTOR,

```