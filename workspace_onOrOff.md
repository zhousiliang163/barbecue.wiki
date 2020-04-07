[返回首页](home)
## url  
/barbecue/workspace/onOrOff  

## method    
get  

## 描述  
启用/禁用

## 请求参数  
```json 
{
  "id":"空间id"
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