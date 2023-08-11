https://developer.mozilla.org/zh-TW/docs/Web/CSS/CSS_Selectors
https://www.w3schools.com/cssref/css_selectors.php

## CSS Selectors

* 選接元素直接子元素  

```
而 > 符号是 CSS 中的一个特殊选择器符号，用于选取元素的直接子元素。

具体地说，> 符号表示一个父元素与子元素之间的关系。当你使用这个符号时，它会选择作为父元素的元素下面直接的子元素，忽略孙子元素等深层次的元素。
```

* 選擇 ID
```
#yourId
```

* first-child 
```
p:first-child

Selects every <p> element that is the first child of its parent
```

* nth-child(n)
> 可用於 class 及 element
```
p:nth-child(2)

Selects every <p> element that is the second child of its parent
```

* ex:
```
css=.option-editor-wrap:nth-child(2) .option-editor .w-e-text
css=.course-classroom-info-header .course-classroom-label:nth-child(3)
```

* [:last-child](https://www.w3schools.com/cssref/sel_last-child.php)
```
p:last-child
```

* :nth-last-child(1)
```
li:nth-last-child(1)
```

* [title~=beautiful]

Selects all elements with a title attribute value containing the word "beautiful"
