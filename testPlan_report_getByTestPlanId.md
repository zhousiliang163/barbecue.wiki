[返回首页](home)
## url  
/barbecue/report/getByTestPlanId  

## method    
get  

## 描述  
根据测试计划id获取测试计划报告

## 请求参数  
```json 
{
  "testPlanId":"测试计划id"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[{    //返回业务数据
        "id":"唯一id",
        "runner":"执行者",
        "startDate":"2022/12/22 11:00:00",
        "endDate":"2022/12/22 11:00:00",
        "planId":"测试计划id"
  }]     
}
```