[返回首页](home)
## url  
/barbecue/testPlan/add  

## method    
post  

## 描述  
添加测试计划 

## 请求参数  
```json 
{
  "name":"名称",
  "remark":"描述",
  "projectId":"项目id"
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