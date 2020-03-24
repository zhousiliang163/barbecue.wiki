[返回首页](home)
## url  
/barbecue/testCaseStep/movePosition  

## method    
post  

## 描述  
移动测试用例步骤的位置

## 请求参数  
```json 
[{
  "id":"节点唯一id",
  "pid":"父节点Id",
  "runOrder":1,//执行顺序
}]
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":null     //返回业务数据
       
}
```