[返回首页](home)
## url  
/barbecue/project/add  

## method    
post  

## 描述  
添加

## 请求参数  
```json 
{
     "remark":"备注",
     "name":"名称",
     "workspaceId":"工作空间id"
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