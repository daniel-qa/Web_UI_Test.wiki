# 常用 DOM 點擊技巧


## Run Keyword And Ignore Error

**Run Keyword And Ignore Error 是 Robot Framework 中的一个关键字，用于执行指定的关键字，并在关键字执行失败时不会抛出错误。它通常用于处理可能失败的操作，同时记录运行结果。**

用法
```
${result} =  Run Keyword And Ignore Error  <keyword>  [<arguments>]
```
< keyword> : 要运行的关键字。

[ < arguments > ] : 传递给关键字的参数。

Run Keyword And Ignore Error 会返回一个两部分的元组：

结果状态: "PASS" 或 "FAIL"。

结果输出: 如果成功，为关键字的返回值；如果失败，为失败的错误消息。

## 示例

### 示例 1: 捕获失败

```
*** Test Cases ***
Handle Failure Example
    ${result} =  Run Keyword And Ignore Error  Should Be Equal  1  2
    Log  Result: ${result[0]}  # 记录状态 ("FAIL")
    Log  Output: ${result[1]}  # 记录错误消息
```

* 输出：

```
Result: FAIL
Output: '1' != '2'
```

### 示例 2: 条件处理

```
*** Test Cases ***
Conditional Handling Example
    ${result} =  Run Keyword And Ignore Error  Should Be Equal  1  1
    Run Keyword If  '${result[0]}' == 'PASS'  Log  Test Passed
    Run Keyword If  '${result[0]}' == 'FAIL'  Log  Test Failed
```

### 示例 3: 实际使用场景

当测试用例中某些操作的失败不会影响后续执行时，可以使用此关键字。例如：

```
*** Test Cases ***
Proceed Even If Failure
    ${result} =  Run Keyword And Ignore Error  Click Button  invalid_button_locator
    Log  Button click status: ${result[0]}
    Log  Continuing with test execution...
```
即使 Click Button 失败，测试仍然会继续执行。


## Wait Until Element Is Visible

```
# 等待下一题按钮出现，等待时间为10秒
Wait Until Element Is Visible    css=.pageCtl2 button:nth-child(2)    timeout=10s
```