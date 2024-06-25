# following

following 抓取目前節點之後的元素

```
xpath=(.//*[normalize-space(text())='Cancel' or normalize-space(text())='取消'])[3]/following::button[1]
```
```
xpath=//*[@class='section-title']/following::label[2]
```


EX:

```
//div[[@class](http://twitter.com/class)=”nav-fill”]/following::div[2]
//div[[@class](http://twitter.com/class)=”nav-fill”]/following::div[[@class](http://twitter.com/class)=”nav-search-submit nav-sprite”]
```

![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/following%20%E7%AF%84%E4%BE%8B.webp)