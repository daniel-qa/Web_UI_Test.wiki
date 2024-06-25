# ancestor-axis

#1) Ancestor


**Agenda**: To identify the ancestor element from the context node.

**XPath#1**: //div[@class=’Mammal’]/ancestor::div

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/ancestor-axis.png?raw=true)


The XPath “//div[@class=’Mammal’]/ancestor::div” throws two matching nodes:

* Vertebrate, as it is the parent of “Mammal”, hence it is considered the ancestor too.

* Animal as it the parent of the parent of “Mammal”, hence it is considered an ancestor.

Now, we only need to identify one element which is the “Animal” class. We can use the XPath as mentioned below.

```
XPath#2: //div[@class='Mammal']/ancestor::div[@class='Animal']
```

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/ancestor-axis-example.png?raw=true)