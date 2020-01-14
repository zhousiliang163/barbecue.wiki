[返回首页](home)
## url  
/barbecue/variable/global/add 

## method    
post  

## 描述  
添加全局变量

## 请求参数  
```json 
{
  "key":"key",
  "value":"value",
  "type":"string",//变量数值类型：string、int、array
  "projectId":"项目id",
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