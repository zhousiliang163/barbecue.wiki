[返回首页](home)
## url  
/barbecue/testCase/getChildByTestPlanIdAndPId  

## method    
get  

## 描述  
根据测试计划id和父id获取子文件夹和测试用例

## 请求参数  
```json 
{
  "testPlanId":"测试计划id",
  "pid":"父id"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[{     //返回业务数据
       "id":"id",
       "creator":"admin",
       "createDate":"2020/2/12 11:00:00",
       "modifier":"admin",
       "modifyDate":"2020/2/12 11:00:00",
       "status":1,
       "pid":"上级id",
       "name":"名称",
       "type":1,
       "testPlanId":"测试计划id",
       "remark":"备注",
       "enable":1,
       "runOrder":1,
       "runModel":1  //0-执行失败时，中断同级用例执行;1-执行失败时，继续执行


  }]     
}
```