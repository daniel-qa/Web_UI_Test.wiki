## Katalon Recorder Command Line

* [安裝 katalon-recorder-cli](https://www.npmjs.com/package/katalon-recorder-cli)

```
npm install kr-cli
```

https://blog.csdn.net/zyx980524/article/details/118544152


* 使用 KR CLI 作为测试器

如果您是测试人员，您可以将 KR 测试集成到 CI/CD 管道中，以定期或在特定条件下执行它们，而无需人工干预。

* Executing a test suite with data files
```
kr-cli run <browser> <pathToHtmlFile> --report <pathToReportFolder> --data <pathToData1>
```

