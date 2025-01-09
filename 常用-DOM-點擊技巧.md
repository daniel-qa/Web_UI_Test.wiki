# 常用 DOM 點擊技巧


## Run Keyword And Ignore Error

Run Keyword And Ignore Error 是 Robot Framework 中的一个关键字，用于执行指定的关键字，并在关键字执行失败时不会抛出错误。它通常用于处理可能失败的操作，同时记录运行结果。

用法
```
${result} =  Run Keyword And Ignore Error  <keyword>  [<arguments>]
```
<keyword>: 要运行的关键字。

[<arguments>]: 传递给关键字的参数。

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