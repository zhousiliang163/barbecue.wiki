[返回首页](home)
## url  
/barbecue/testPlan/getByProjectId  

## method    
get  

## 描述  
根据项目id获取测试计划列表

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
        "id":"唯一id",
        "creator":"",
        "createDate":"2022/12/22 11:00:00",
        "modifier":"",
        "modifyDate":"2022/12/22 11:00:00",
        "status":1,
        "name":"名称",
        "remark":"描述"
  }]     
}
```