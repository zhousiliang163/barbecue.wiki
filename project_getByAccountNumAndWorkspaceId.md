[返回首页](home)
## url  
/barbecue/project/getByAccountNumAndWorkspaceId  

## method    
get  

## 描述  
根据用户和工作空间获取项目 

## 请求参数  
```json 
{
  "accountNum":"登陆用户账号",
  "workspaceId":"工作空间id"
}
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[{        //返回业务数据
          "id":"唯一id",
          "creator":"admin",
          "createDate":"2020/12/22 22:11:00",
          "modifier":"修改者",
          "modifyDate":"2020/12/22 22:11:00",
          "status":1,  //1-在用;0-删除
          "remark":"备注”,
          "enable":1,   //1-启用;0-停用
          "name":"名称"
  }]
}
```