案例：  
1. 新建`findstr.bat`文件
2. 文件内容: `(if "%IP%"=="flex/app/why/adm.jsx" (echo "456") else (echo "123") ) | findstr "4" > nul`
3. 运行`findstr.bat`, 现象会反复执行`findstr.bat`里 包含`findstr`指令之上的内容

分析：  
由于文件名和系统扩展命令同名, 导致`findstr`是反复执行`findstr.bat`文件
