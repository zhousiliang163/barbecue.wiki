[返回首页](home)
## url  
/barbecue/variable/global/getAllByEnvId 

## method    
get  

## 描述  
根据环境id获取所有变量

## 请求参数  
```json 
{
  "envId":"环境Id"
}

```

## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":[    //返回业务数据
    {
       "key":"key",
       "value":"value",
       "type":"string",//变量数值类型：string、int、array
       "remark":"描述"
     }
  ]    
}
```