## 工作空间管理
* [根据登录用户获取工作空间](workspace_getByAccountNum)  

## 项目管理
* [根据用户和工作空间获取项目](project_getByAccountNumAndWorkspaceId)   

## 测试计划
* [新增测试计划](testPlan_add) 
* [删除测试计划](testPlan_delete) 
* [修改测试计划](testPlan_edit)
* [测试计划列表](testPlan_list) 
* [执行测试计划]-(testPlan_run) 
* [查看执行结果]-(testPlan_viewRunResult) 

## 测试用例/文件夹管理
* [新增测试用例/文件](testCase_add) 
* [修改测试用例/文件](testCase_edit) 
* [删除测试用例/文件](testCase_delete) 
* [根据测试计划id获取文件夹和测试用例](testCase_getChildByTestPlanId) 
* [根据文件夹id获取子文件夹和测试用例](testCase_getChildByFoldId) 
* [启用/禁用测试用例/文件](testCase_onOrOff) 

## 全局变量管理
* [新增](variable_global_add) 
* [删除](variable_global_delete) 
* [修改](variable_global_edit)
* [列表](variable_global_list)  

## 环境管理
* [新增](environment_add) 
* [删除](environment_delete) 
* [修改](environment_edit)
* [列表](environment_list)  

## 环境变量管理
* [新增](variable_environment_add) 
* [删除](variable_environment_delete) 
* [修改](variable_environment_edit)
* [列表](variable_environment_list)  

## 测试计划变量管理
* [新增](variable_testPlan_add) 
* [删除](variable_testPlan_delete) 
* [修改](variable_testPlan_edit)
* [列表](variable_testPlan_list)  

## 测试用例步骤管理  
* [根据测试用例Id获取步骤](testCaseStep_getStepListByTestCaseId)  
* [根据步骤Id获取子步骤](testCaseStep_getChildStepListByStepId) 
* [删除步骤](testCaseStep_deleteByStepId) 
### http步骤
* [保存](testCaseStep_http_save) 
* [发送](testCaseStep_http__send) 
