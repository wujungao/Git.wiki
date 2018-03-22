# <center> Git 代码pull and push操作指南 </center>

## 背景
	日常使用git过程中，如果pull and push操作不当，有可能导致旧代码覆盖新代码的问题。
	比如：强制push自己本地的repository到远端服务器，或者解决冲突的过程选择了错误的版本。
	
	那么，如何尽可能的减少这些错误呢？
	
## Git日常代码更新流程，防止代码覆盖的发生

	1. 各个开发者，在本机创建自己的develop分支，并在这个分支上开发等等。

	2. 当开发完成，需要push代码至远端服务器时。
	   注意，此时应该首先切换到跟踪了远端develop的分支，并且执行pull操作。
	   
	   pull之后，如果有冲突，则一定要以服务器端的代码为准。
	   
	3. 然后，在此分支上，执行merge 自己的develp到这个分支。
	   如果有冲突，以自己develop分支为准。
	   
	   然后，再push代码至远端服务器。
	   
### 举例

	1. git checkout develop.
	2. git branch wujungao-dev
	3. git checkout wujungao-dev
	
	4. developing on the wujungao-dev
	5. now,i want to push my wujungao-dev code to server
	
	6. git checkout develop
	7. git pull
	8. keep remote code when fix conflict

	9. git merge wujungao-dev
	10. keep wujungao-dev code when fix conflict

	11. git push

### 流程图

![](https://github.com/wujungao/Git/blob/master/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9Cgit_%E9%98%B2%E6%AD%A2%E6%96%B0%E4%BB%A3%E7%A0%81%E8%A2%AB%E6%97%A7%E4%BB%A3%E7%A0%81%E8%A6%86%E7%9B%96_%E7%9A%84%E9%97%AE%E9%A2%98.jpg)

	   
### 总结

	1. 禁止强制执行git push
	
	2. 按照以上pull and push流程，就不会存在旧代码覆盖新代码问题