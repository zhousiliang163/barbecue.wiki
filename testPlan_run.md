[返回首页](home)
## url  
/barbecue/testPlan/run  

## method    
get  

## 描述  
执行测试计划 

## 请求参数  
```json 
{
  "testPlanId":"测试计划唯一id",
  "envCode":"环境code"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":{    //返回业务数据
         "overview":{  //概览
               "total":20,//测试用例总数
               "runnedNum":20,//已经执行总数
               "successNum":10,
               "failNum":10,
               "failRate":"50%"
         },
         "details":{   //详情
             "all":[
                {
                   "id":"唯一id",
                   "name":"名称",
                   "type":1,//1-文件夹；2-测试用例
                   "total":20,//测试用例总数
                   "runnedNum":20,//已经执行总数
                   "failNum":10,
                   "childList":[
                          {
                             "id":"唯一id",
                             "name":"名称",
                             "type":2,//1-文件夹；2-测试用例
                             "result":{
                                  "success":true,
                                  "errorCode":"01",//01-测试用例程序执行异常；02-业务失败
                                  "success":true,

                                  "data":[
                                    {
                                        "stepName":"名称",
                                        "type":1,//1-http；4-断言
                                        "typeName":"http",
                                        "re
                                        "
                                        "response":{
                                              "time":"200ms",
                                              "statusCode":"200"
                                         },
                                         "childList":[
                                              {
                                                 "stepName":"名称",
                                                 "type":4,//1-http；4-断言
                                                 
                                              }
                                         ]
                                    }
                                 ]

                              }
                          
                           }
                      ]
                 }
              ]
         }    
  }
}
```

```json
{
    "success": true,
    "msg": "操作成功",
    "data": {
        "overview": {
            "total": 20,
            "runnedNum": 20,
            "successNum": 10,
            "failNum": 10,
            "failRate": "50%"
        },
        "details": {
            "all": [
                {
                    "id": "唯一id",
                    "name": "名称",
                    "type": 1,
                    "total": 20,
                    "runnedNum": 20,
                    "failNum": 10,
                    "childList": [
                        {
                            "id": "唯一id",
                            "name": "名称",
                            "type": 2,
                            "result": {
                                "success": true,
                                "errorCode": "01",
                                "data": [
                                    {
                                        "stepName": "名称",
                                        "type": 1,
                                        "typeName": "http",
                                        "response": {
                                            "time": "200ms",
                                            "statusCode": "200"
                                        },
                                        "childList": [
                                            {
                                                "stepName": "名称",
                                                "type": 4
                                            }
                                        ]
                                    }
                                ]
                            }
                        }
                    ]
                }
            ]
        },
        "error": []
    }
}
```