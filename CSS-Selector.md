https://developer.mozilla.org/zh-TW/docs/Web/CSS/CSS_Selectors
https://www.w3schools.com/cssref/css_selectors.php

## CSS Selectors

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
