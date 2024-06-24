# normalize-space  

[#](https://blog.csdn.net/zhusongziye/article/details/89436151)

* XPATH 範例

下面这个菜单中，要点击“货运表现”，我们来看一下[xpath](https://so.csdn.net/so/search?q=xpath&spm=1001.2101.3001.7020)， 菜单中的所有项的id都是“vertab”，所以不能用id来定位，那么先用文本的xpath试试

```
//a[text()='货运表现']
```
![](https://github.com/daniel-qa/Web_UI_Test/blob/master/PIC/normalize-space-%E7%AF%84%E4%BE%8B.png?raw=true)