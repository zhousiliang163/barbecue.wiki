[返回首页](home)
## url  
/barbecue/testCaseStep/save  

## method    
post  

## 描述  
步骤操作，包括：新增、修改。

## 请求参数  
```json 
{       
          "id":"唯一id",//新增时为空
          "remark":"备注",
          "pid":"上级步骤id",
          "testCaseId":"测试用例id",
          "stepName":"步骤名称",
          "type":1,//步骤类型 1-http;202-if;203-while;201-循环控制器
          "stepConfig":"字符串，详细格式，请单击【步骤配置】",
          "isScript":true,
          "runOrder":1,
          "scriptContent":"脚本内容"
}
```
[步骤配置](testCaseStep_config)
## 响应  
```json 
{
  "success":true,  //false-失败，true-成功
  "msg":"操作成功",//操作结果信息
  "data":null     //返回业务数据
       
}
```