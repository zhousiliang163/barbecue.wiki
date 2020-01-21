[返回首页](home)
## url  
/barbecue/testCase/edit  

## method    
post  

## 描述  
修改测试用例和文件夹

## 请求参数  
```json 
{
  "id":"唯一id",
  "pid":"父文件夹Id",
  "name":"名称",
  "runOrder":1,//执行顺序
  "remark":"描述"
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