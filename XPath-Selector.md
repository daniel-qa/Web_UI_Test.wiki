# XPath Selector

## 簡化技巧

```
xpath=//*[text()='增加學生']/../..//div[@class='ivu-modal-footer']/button[contains(@class,'ivu-btn-primary')]

# 簡化

xpath=//*[text()='增加學生']/../..//*[contains(@class,'ivu-btn-primary')]

```

### xpah 再 xpath
```
xpath=//div[@class='selectClass']//*[text()='tester']

xpath=//div[@class='v-transfer-dom'][2]//input
```
### 通過父節點獲取其哥哥節點
```
print driver.find_element_by_xpath("//div[@id='D']/../div[1]").text
```
### Select Last Element

```
(//element[@name='D'])[last()]
```

```
xpath=(//div[contains(@class,'platform-item')])[last()]
```

> 也可以不用括號起來

```
xpath=//*[contains(@class,'platform-item')][last()]
```

> 間接定位可以直接接著 //
```
xpath=//*[contains(@class,'platform-item')][last()]//*[contains(@class,'ivu-icon-md-trash')]
```

### 抓取多個相同 element 的陣例，並用Index 定址
```
xpath=(.//*[normalize-space(text()) and normalize-space(.)='取消'])[13]
```
```
xpath=(.//*[normalize-space(text()) and normalize-space(.)='取消'])[13]/following::button[1]
```
