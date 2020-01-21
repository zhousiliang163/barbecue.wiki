[返回首页](home)
## url  
/barbecue/testCaseStep/getChildsByTestCaseIdAndPId  

## method    
get  

## 描述  
根据测试用例id和父步骤Id获取子步骤 

## 请求参数  
```json 
{
  "pid":"父步骤id",
  "testCaseId":"测试用例id"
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
          "remark":"备注",
          "enable":1,   //1-启用;0-停用
          "pid":"上级步骤id",
          "testCaseId":"测试用例id",
          "isScript":1,//1-是；0-否
          "stepName":"步骤名称",
          "type":1,//步骤类型
          "stepConfig":"详细内容，请单击【步骤配置】",
          "scriptContent":"脚本内容"
  }]
}
```
[步骤配置](testCaseStep_config)