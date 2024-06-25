# child

[#](https://www.softwaretestinghelp.com/xpath-axes-tutorial/)

```
「child axis」選擇直接的子節點，而「following-sibling axis」則選擇同級中在指定節點之後的節點。
```

**#3) Child**

**Agenda**: To identify the child of context node “Mammal”.

**XPath#1**: //div[@class=’Mammal’]/child::div

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/child-axis.png?raw=true)


**XPath#1** helps to identify all the children of context node “Mammal”. If you want to get the specific child element, please use XPath#2.

**XPath#2:** 

```
//div[@class=’Mammal’]/child::div[@class=’Herbivore’]/h5
```

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/child-axis-example.png?raw=true)