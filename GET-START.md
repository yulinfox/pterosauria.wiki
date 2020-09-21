# 简单使用

1. 把工程下载到本地
2. 进入工程目录执行：gradle bootRun
3. 使用postman发送如下请求
```
# 请求路径：http://localhost:9099/test?test=ttt&test1=ttt2
# method：POST
# 请求body
{
	"testText": "text",
	"helloWorld": "hello world",
	"testObj": {
		"objText": "otext",
		"objInt": 1,
		"objObj": {
			"innerData": "myInner"
		}
	}
}
```