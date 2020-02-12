[返回首页](home)
## url  
/barbecue/testCaseStep/http/send  

## method    
post  

## 描述  
http步骤发送

## 请求参数  
```json 
{       
          "id":"唯一id",//新增时为空
          "remark":"备注",
          "pid":"上级步骤id",
          "testCaseId":"测试用例id",
          "stepName":"步骤名称",
          "type":1,//步骤类型
          "stepConfig":"详细内容，请单击【步骤配置】",
          "scriptContent":"脚本内容"
}
```
[步骤配置](testCaseStep_config)
## 响应  
```json 
{
    "success": true,
    "code": 0,
    "msg": "success",
    "data": {
        "body": "{\n    \"testData\": \"12\"\n}",
        "headers": [
            {
                "name": "Content-Type",
                "value": "application/json;charset=UTF-8"
            },
            {
                "name": "Transfer-Encoding",
                "value": "chunked"
            },
            {
                "name": "Date",
                "value": "Wed, 12 Feb 2020 13:55:31 GMT"
            }
        ],
        "statusCode": 200,
        "time": 373,
        "testResults": [
            {
                "assertionName": "fail",
                "success": false,
                "msg": "expected:<1> but was:<2>"
            },
            {
                "assertionName": "success",
                "success": true,
                "msg": null
            }
        ]
    }
}
```