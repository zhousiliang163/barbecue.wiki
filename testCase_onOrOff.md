[返回首页](home)
## url  
/barbecue/testCase/onOrOff  

## method    
get  

## 描述  
启用/禁用测试用例/文件

## 请求参数  
```json 
{
  "id":"测试用例或者文件夹id"
  "enable":1 //1-启用；0-禁用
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