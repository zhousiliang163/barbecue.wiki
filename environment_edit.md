[返回首页](home)
## url  
/barbecue/environment/edit  

## method    
post  

## 描述  
edit环境

## 请求参数  
```json 
{
  "id":"",
  "envCode":"环境code",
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