Welcome to the Web_UI_Test wiki!

## [Katalon Recorder](https://github.com/daniel-qa/Web_UI_Test/wiki/Katalon-Recorder)

## [CSS Selector](https://github.com/daniel-qa/Web_UI_Test/wiki/CSS-Selector)

## [XPath Selector](https://github.com/daniel-qa/Web_UI_Test/wiki/XPath-Selector)

## XPath

* xpah 再 xpath

```
xpath=//div[@class='selectClass']//*[text()='tester']

xpath=//div[@class='v-transfer-dom'][2]//input

```
*通過父節點獲取其哥哥節點
```
print driver.find_element_by_xpath("//div[@id='D']/../div[1]").text
```

* Select Last Element
```
(//element[@name='D'])[last()]
```