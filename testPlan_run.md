[返回首页](home)
## url  
/barbecue/testPlan/run  

## method    
get  

## 描述  
执行测试计划,返回执行结果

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
                    "type": 1,//1-文件夹；2-测试用例
                    "data": {
                        "total": 20,
                        "runnedNum": 20,
                        "failNum": 10
                     },
                    "childList": [
                        {
                            "id": "唯一id",
                            "name": "名称",
                            "type": 2,
                            "result": {
                                "success": true,
                                "errorCode": "01",//01-测试用例程序执行异常；02-业务失败
                                "errorMsg": "错误信息",
                                "data": [
                                    {
                                        "stepName": "名称",
                                        "type": 1,//1-http；4-断言
                                        "typeName": "http",
                                        "result": {
                                            "success": true
                                        },
                                        "response": {
                                            "time": "200ms",
                                            "statusCode": "200"
                                        },
                                        "childList": [
                                            {
                                                "stepName": "名称",
                                                "type": 4,
                                                "typeName": "断言",
                                                "result": {
                                                    "success": true,
                                                    "data": "结果数据"
                                                }
                                            }
                                        ]
                                    },
                                    {
                                        "stepName": "名称",
                                        "type": 4,
                                        "typeName": "断言",
                                        "result": {
                                            "success": true,
                                            "data": "结果数据"
                                        }
                                    }
                                ]
                            }
                        }
                    ]
                },
                {
                    "id": "唯一id",
                    "name": "名称",
                    "type": 2,
                    "result": {
                        "success": true,
                        "errorCode": "01",
                        "errorMsg": "错误信息",
                        "data": [
                            {
                                "stepName": "名称",
                                "type": 1,
                                "typeName": "http",
                                "result": {
                                    "success": true
                                },
                                "response": {
                                    "time": "200ms",
                                    "statusCode": "200"
                                },
                                "childList": [
                                    {
                                        "stepName": "名称",
                                        "type": 4,
                                        "typeName": "断言",
                                        "result": {
                                            "success": true,
                                            "data": "结果数据"
                                        }
                                    }
                                ]
                            },
                            {
                                "stepName": "名称",
                                "type": 4,
                                "typeName": "断言",
                                "result": {
                                    "success": true,
                                    "data": "结果数据"
                                }
                            }
                        ]
                    }
                }
            ],
            "error": [
                {
                    "id": "唯一id",
                    "name": "名称",
                    "type": 1,
                    "data": {
                        "total": 20,
                        "runnedNum": 20,
                        "failNum": 10
                     },
                    "childList": [
                        {
                            "id": "唯一id",
                            "name": "名称",
                            "type": 2,
                            "result": {
                                "success": true,
                                "errorCode": "01",
                                "errorMsg": "错误信息",
                                "data": [
                                    {
                                        "stepName": "名称",
                                        "type": 1,
                                        "typeName": "http",
                                        "result": {
                                            "success": true
                                        },
                                        "response": {
                                            "time": "200ms",
                                            "statusCode": "200"
                                        },
                                        "childList": [
                                            {
                                                "stepName": "名称",
                                                "type": 4,
                                                "typeName": "断言",
                                                "result": {
                                                    "success": true,
                                                    "data": "结果数据"
                                                }
                                            }
                                        ]
                                    },
                                    {
                                        "stepName": "名称",
                                        "type": 4,
                                        "typeName": "断言",
                                        "result": {
                                            "success": true,
                                            "data": "结果数据"
                                        }
                                    }
                                ]
                            }
                        }
                    ]
                },
                {
                    "id": "唯一id",
                    "name": "名称",
                    "type": 2,
                    "result": {
                        "success": true,
                        "errorCode": "01",
                        "errorMsg": "错误信息",
                        "data": [
                            {
                                "stepName": "名称",
                                "type": 1,
                                "typeName": "http",
                                "result": {
                                    "success": true
                                },
                                "response": {
                                    "time": "200ms",
                                    "statusCode": "200"
                                },
                                "childList": [
                                    {
                                        "stepName": "名称",
                                        "type": 4,
                                        "typeName": "断言",
                                        "result": {
                                            "success": true,
                                            "data": "结果数据"
                                        }
                                    }
                                ]
                            },
                            {
                                "stepName": "名称",
                                "type": 4,
                                "typeName": "断言",
                                "result": {
                                    "success": true,
                                    "data": "结果数据"
                                }
                            }
                        ]
                    }
                }
            ]
        }
    }
}
```