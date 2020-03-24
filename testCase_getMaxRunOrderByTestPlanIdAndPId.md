[返回首页](home)
## url  
/barbecue/testCase/getMaxRunOrderByTestPlanIdAndPId  

## method    
get  

## 描述  
根据测试计划id和父id获取子文件夹或者测试用例中最大的runOrder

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
  "data":1   //最大的runOrder
}
```