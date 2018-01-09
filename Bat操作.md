### svnlook
svnlook是检验Subversion版本库不同方面的命令行工具，它不会对版本库有任何修改—它只是用来“看”。svnlook通常被版本库钩子使用，但是版本库管理也会发现它在诊断目的上也非常有用。  

svnlook选项  
svnlook的选项是全局的，就像svn和svnadmin；然而，大多数选项只会应用到一个子命令，因为svnlook的功能是（有意的）限制在一定范围的。
* --revision (-r) 指定要进行检查的特定修订版本。
* --transaction (-t) 指定一个希望检查的特定事物ID。

svnlook cat 导出提交的文件:  `svnlook cat -t $TXN $REPOS $FILE > %filePath%`   注意 3个参数都要传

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

### for
```
FOR /F ["options"] %%i IN (file) DO command
FOR /F ["options"] %%i IN ("string") DO command
FOR /F ["options"] %%i IN ('command') DO command
```
> 主要用来处理文件和一些命令的输出结果。
* file代表一个或多个文件
* string 代表字符串
* command代表命令
```
for /f "tokens=2,* delims= " %%i in (a.txt) do ( echo %%i %%j )
```
以上例子 每行以空格作为分割符，输出第2列和剩余列，可以是区间， 2-6 代表第2至6列
* delims 用来告诉for每一行应该拿什么作为分隔符，默认的分隔符是空格和tab键  
  **因此 当循环后的每一行里面包含空格时，`for /f %%i in (a.txt) do echo %%i`只能输出空格前的字符**
* tokens 当通过delims将每一行分为更小的元素时，由它来控制要取哪一个或哪几个
### set
`set flag="A"` `flag`的值为"A" 包含双引号  
`set flag ="A"` `flag空格`的值为"A" `flag`是没有值的  
`"A"` 和 `A` 是2个不同的值   
set的值在if/for `()`内不生效 `()`外生效
### 文件操作
#### rd 删除文件夹  
/s参数表示删除该文件夹及其下面的子目录和文件  
/q参数表示，不需要确认
#### md 创建文件夹
`if not exist "C:\VTS\" mkdir C:\VTS`  
### 字符串操作
#### 截取字符串
`%string:~%start%,%len%%`
```
C:\Users\John>set string=Abc_123
C:\Users\John>echo %string%
Abc_123
C:\Users\John>echo %string:~4,3%
123
``` 
### 时间戳
```
set timestamp=%date:~0,10%%time%
echo %timestamp%
```