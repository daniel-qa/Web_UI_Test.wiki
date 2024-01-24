[Mozilla CSS Selectors](https://developer.mozilla.org/zh-TW/docs/Web/CSS/CSS_Selectors)

[W3CSchcool CSS Selectors](https://www.w3schools.com/cssref/css_selectors.php)

> p.s recorder 和 cherome 的版本，可能會造成 selector 寫法上的些微差異，要注意

* RF 中執行 javascript ，使用 querySelector 進行 DOM click
```
# Execute JavaScript to simulate clicking on an element using CSS selector
Execute JavaScript  document.querySelector('button[id="myButton"]').click();

# Alternatively, using CSS selector directly
# Execute JavaScript  document.querySelector('button#myButton').click();
```

***

## CSS Selectors

* 選取元素直接子元素  ＇＞＇

```
而 > 符号是 CSS 中的一个特殊选择器符号，用于选取元素的直接子元素。

具体地说，> 符号表示一个父元素与子元素之间的关系。它会选择作为父元素的元素下面直接的子元素，忽略孙子元素等深层次的元素。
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
