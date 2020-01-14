[返回首页](home)
## url  
/barbecue/variable/global/save  

## method    
post  

## 描述  
全局变量操作

## 请求参数  
```json 
[
{
  "id":"",
  "name":"名称",
  "type":1,//1-文件夹；2-测试用例
  "testPlanId":"测试计划id",
  "remark":"描述"
},

]
```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":null     //返回业务数据
       
}
```