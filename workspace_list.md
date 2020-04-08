[返回首页](home)
## url  
/barbecue/workspace/list  
## method    
get  
## 描述  
列表 
## 请求参数  
```json 
{
  "enable":1,//1-启用;0-停用
  "name":"名称",
}
```
## 响应  
```json 
{
 "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":{
        "pageNo":1,//页号
        "pageSize":20,//每页大小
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
}
```