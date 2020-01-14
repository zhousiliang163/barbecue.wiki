[返回首页](home)
## url  
/barbecue/testCaseStep/http/save  

## method    
post  

## 描述  
http步骤操作

## 请求参数  
```json 
{        
          "id":"唯一id",
          "remark":"备注”,
          "enable":1,   //1-启用;0-停用
          "pid":"上级步骤id",
          "testCaseId":"测试用例id",
          "isScript":1,//1-是；0-否
          "stepConfig":"",
          "scriptContent":"脚本内容"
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