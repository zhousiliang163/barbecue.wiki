[返回首页](home)
## url  
/barbecue/workspace/getByAccountNum  
## method    
get  
## 描述  
根据登录用户获取工作空间 
## 请求参数  
```json 
{
  "accountNum":"登陆用户账号"
}
```
## 响应  
```json 
{
 "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[{        //返回业务数据
         "id":"空间唯一id",
         "creator":"admin",
         "createDate":"2020/12/22 22:11:00",
         "modifier":"修改者",
         "modifyDate":"2020/12/22 22:11:00",
         "status":1,  //1-在用;0-删除
         "remark":"备注”,
         "enable":1,   //1-启用;0-停用
         "name":"空间名称"
   }]
}
```