[返回首页](home)
## url  
/barbecue/testCaseStep/getMaxRunOrderByTestCaseIdAndPId  

## method    
get  

## 描述  
根据测试用例id和父步骤Id获取子步骤中最大的runOrder

## 请求参数  
```json 
{
  "pid":"父步骤id",
  "testCaseId":"测试用例id"
}
```

## 响应  
```json
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":1
}
```