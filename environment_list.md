[返回首页](home)
## url  
/barbecue/environment/list  

## method    
get  

## 描述  
环境列表

## 请求参数  
```json 
{
  "projectId":"项目id"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[{    //返回业务数据
      
      "id":"",
      "envCode":"环境code",
      "projectId":"项目id",
      "remark":"描述"

  }]     
}
```
