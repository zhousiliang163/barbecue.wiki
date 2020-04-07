## 工作空间管理
* [获取工作空间](workspace_getByAccountNum)  
* [列表](workspace_list)  
* [新增工作空间](workspace_add) 
* [启用/禁用工作空间](workspace_onOrOff) 
* [修改工作空间](workspace_edit) 

## 项目管理
* [根据工作空间获取项目](project_getByAccountNumAndWorkspaceId)   
* [列表](project_list)  
* [新增](project_add) 
* [启用/禁用](project_onOrOff) 
* [修改](project_edit) 

## 测试计划
* [新增测试计划](testPlan_add) 
* [删除测试计划](testPlan_delete) 
* [修改测试计划](testPlan_edit)
* [根据项目id获取测试计划列表](testPlan_getByProjectId) 
* [执行测试计划和查看执行结果](testPlan_run) 

## 测试计划报告
* [根据测试计划id获取报告](testPlan_report_getByTestPlanId) 
* [根据报告id获取报告详情](testPlan_report_getReportDetailByReportId) 


## 测试用例/文件夹管理
* [新增测试用例/文件](testCase_add) 
* [修改测试用例/文件](testCase_edit) 
* [删除测试用例/文件](testCase_delete) 
* [根据测试计划id和父id获取子文件夹和测试用例](testCase_getChildByTestPlanIdAndPId) 
* [根据测试计划id和父id获取子文件夹或者测试用例中最大的runOrder](testCase_getMaxRunOrderByTestPlanIdAndPId) 
* [移动测试用例、文件夹的位置](testCase_movePosition) 
* [启用/禁用测试用例/文件](testCase_onOrOff) 
* [执行测试用例](testCase_run) 

## 全局变量管理
* [保存](variable_global_save) 
* [获取所有变量](variable_global_getAllByProjectId)  

## 环境管理
* [新增](environment_add) 
* [删除](environment_delete) 
* [修改](environment_edit)
* [根据项目id获取环境](environment_listByProjectId)  

## 环境变量管理
* [保存](variable_environment_save) 
* [获取所有变量](variable_environment_getAllByEnvCode)  

## 测试计划变量管理
* [保存](variable_testPlan_save) 
* [获取所有变量](variable_testPlan_getAllByTestPlanId)  

## 测试用例步骤管理  
* [根据测试用例id和父步骤Id获取子步骤](testCaseStep_getChildsByTestCaseIdAndPId) 
* [根据测试用例id和父步骤Id获取子步骤中最大的runOrder](testCaseStep_getMaxRunOrderByTestCaseIdAndPId) 
* [移动测试用例步骤的位置](testCaseStep_movePosition) 
* [删除步骤](testCaseStep_deleteByStepId) 
* [保存步骤](testCaseStep_save) 
* [http发送](testCaseStep_http__send) 