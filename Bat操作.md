### svnlook
svnlook是检验Subversion版本库不同方面的命令行工具，它不会对版本库有任何修改—它只是用来“看”。svnlook通常被版本库钩子使用，但是版本库管理也会发现它在诊断目的上也非常有用。  

svnlook选项  
svnlook的选项是全局的，就像svn和svnadmin；然而，大多数选项只会应用到一个子命令，因为svnlook的功能是（有意的）限制在一定范围的。
* --revision (-r) 指定要进行检查的特定修订版本。
* --transaction (-t) 指定一个希望检查的特定事物ID。

### findstr
* /I 指定搜索不分大小写。  
* /R 将搜索字符串作为正则表达式使用。   
  `findstr /r "icq msn" 123.txt`  
  在123.txt中查找包含有 “icq”或“msn”的行，**查找的多个字符串间用空格隔格开**。
* /C:string 使用指定字符串作为文字搜索字符串。
### 是否包含字符串
```
set EXISTS_FLAG=false  
echo %JAVA_OPTS%|find "Xdebug">nul&&set EXISTS_FLAG=true  
if "%EXISTS_FLAG%"=="true" (  
    echo 1  
) else (  
    echo 2  
) 
```
### %ERRORLEVEL%
ERRORLEVEL，正常执行为0，执行出错>0