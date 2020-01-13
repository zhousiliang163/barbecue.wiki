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
                   "child":[
                          {
                             "id":"唯一id",
                             "name":"名称",
                             "type":2,//1-文件夹；2-测试用例
                             "stepList":[
                                    {
                                        "stepName":"名称",
                                        "type":1,//1-http；4-断言
                                        "response":{
                                              "time":"200ms",
                                              "statusCode":"200"
                                         },
                                         "child":[
                                              {
                                                 "stepName":"名称",
                                                 "type":4,//1-http；4-断言
                                                 
                                              }
                                         ]
                                    }
                              ]
                           }
                      ]
                 }
              ]
         }    
  }
}
```