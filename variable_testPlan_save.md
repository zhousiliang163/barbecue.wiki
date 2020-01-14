[返回首页](home)
## url  
/barbecue/variable/testPlan/save  

## method    
post  

## 描述  
测试计划变量操作

## 请求参数  
```json 
{
  "testPlanId":"测试计划id",
  "variables":[
     {
       "key":"key",
       "value":"value",
       "type":"string",//变量数值类型：string、int、array
       "remark":"描述"
     }
  ]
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