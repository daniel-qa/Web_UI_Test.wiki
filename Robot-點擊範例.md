# Robot 點擊範例


## 點擊範例1

點擊後忽略錯誤，元件等待

```
Log    處理可能跳出的重覆提示
${BUTTON} =    Set Variable    xpath=//*[contains(@class,'ivu-modal-confirm-head-icon-confirm')]/../..//*[contains(@class,'ivu-btn-primary')]

${result} =  Run Keyword And Ignore Error  Click Button  ${BUTTON}
Log  Button click status: ${result[0]}

# 等待下一题DOM出现，等待时间为10秒
Wait Until Element Is Visible    xpath=//div[contains(text(),'試卷') or contains(text(),'试卷') or contains(text(),'Exam Files')]    timeout=10s

```

* 使用 Set Variable：

变量赋值需要通过 Set Variable 显式指定。
直接 = 后跟值的方式，只适用于简短文本（非复杂表达式）。