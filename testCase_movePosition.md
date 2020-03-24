[返回首页](home)
## url  
/barbecue/testCase/movePosition  

## method    
post  

## 描述  
添加测试用例和文件夹

## 请求参数  
```json 
{
  "pid":"父文件夹Id",
  "name":"名称",
  "type":1,//1-文件夹；2-测试用例
  "testPlanId":"测试计划id",
  "runOrder":1,//执行顺序
  "remark":"描述"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":null     //返回业务数据
       
}
```