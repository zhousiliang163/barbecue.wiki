[返回首页](home)
## url  
/barbecue/testCase/delete  

## method    
get  

## 描述  
delete测试用例、文件夹 

## 请求参数  
```json 
{
  "id":"测试用例或者文件夹id"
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