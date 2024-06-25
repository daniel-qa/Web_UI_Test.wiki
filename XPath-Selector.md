# XPath Selector

## [normalize-space](https://github.com/daniel-qa/Web_UI_Test/wiki/normalize%E2%80%90space)

## [following-sibling](https://github.com/daniel-qa/Web_UI_Test/wiki/following%E2%80%90sibling)

## [following](https://github.com/daniel-qa/Web_UI_Test/wiki/following)

## [ancestor](https://github.com/daniel-qa/Web_UI_Test/wiki/ancestor%E2%80%90axis)

## [child](https://github.com/daniel-qa/Web_UI_Test/wiki/xpath%E2%80%90child)

* 選取最後一個元件

```
xpath=//div[@class='notify-list-wrap']//div[@class='notify-item'][last()]//button[2]

# 倒數第二個
xpath=//div[@class='notify-list-wrap']//div[@class='notify-item'][last()-1]//button[2]
```

* 定址
```
xpath=(.//*[normalize-space(text()) and normalize-space(.)='取消'])[2]/following::span[1]
```
```
xpath=(.//*[normalize-space(text()) and normalize-space(.)='學科網'])[1]/following::span[2]
```

following：選擇當下節點，之後往下的元素（直接往下）


* 說明
```
(.//*[normalize-space(text()) and normalize-space(.)='取消']) : 这个 XPath 表达式选择所有文本为“取消”的元素。

/following::span[1]：这部分选择第一个出现在步骤 1 中选择的元素之后的 <span> 元素。
```

* normalize-space(text())  [#](https://developer.mozilla.org/en-US/docs/Web/XPath/Functions/normalize-space)
```
字串前後如果有空白，則刪除重覆的空白，只保留一個空白。

此normalize-space 函數從字串中移除前導和尾隨空白，用單一空格替換空白字元序列，然後傳回結果字串。
```

* normalize-space(.)='取消'
```
normalize-space(.)='取消' 是一个 XPath 表达式，它用于匹配当前节点的文本内容，并检查是否等于“取消”。
```

* following

```
/following::span[1]：这部分选择第一个出现在步骤 1 中选择的元素之后的 <span> 元素。
```

***

* 这两个XPath表达式确实是不同的，主要是因为它们的起始点不同。

```
(//*[normalize-space(text()) and normalize-space(.)='取消'])[2]
(.//*[normalize-space(text()) and normalize-space(.)='取消'])[2]
```

(//*[normalize-space(text()) and normalize-space(.)='取消'])[2]：这个表达式会首先查找所有包含文本内容为“取消”的元素，然后选择第二个匹配到的元素。

这意味着**它会在文档中的任何位置查找“取消”文本内容的元素，并选择第二个匹配到的元素**。

(.//*[normalize-space(text()) and normalize-space(.)='取消'])[2]：这个表达式首先会在当前上下文节点下查找所有包含文本内容为“取消”的元素，然后选择第二个匹配到的元素。因为表达式以 . 开头，所以它的上下文节点是当前节点，而不是整个文档。

这意味着**它会在当前节点的子节点中查找包含“取消”文本内容的元素，并选择第二个匹配到的元素**。

**虽然这两个表达式都会选择文本内容为“取消”的第二个匹配元素，但它们的搜索范围和起始点是不同的**。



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
