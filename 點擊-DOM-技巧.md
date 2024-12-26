# 點擊 DOM 技巧


## 點擊後，繼續執行

```
${result}=    Run Keyword And Ignore Error    Click Button    ${BUTTON}
Log    Result: ${result}
```

* 应用场景：

避免因临时性错误（例如元素未加载完成）导致测试中断。
用于尝试操作但对结果不敏感的场景。
这样设置后，无论点击操作是否成功，测试都会继续执行后续步骤。