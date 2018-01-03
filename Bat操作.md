### svnlook
svnlook是检验Subversion版本库不同方面的命令行工具，它不会对版本库有任何修改—它只是用来“看”。svnlook通常被版本库钩子使用，但是版本库管理也会发现它在诊断目的上也非常有用。  

svnlook选项  
svnlook的选项是全局的，就像svn和svnadmin；然而，大多数选项只会应用到一个子命令，因为svnlook的功能是（有意的）限制在一定范围的。
* --revision (-r) 指定要进行检查的特定修订版本。
* --transaction (-t) 指定一个希望检查的特定事物ID。
