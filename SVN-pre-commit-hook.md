> 此文件针对版本库别设置
```
set REPOS=%1
set TXN=%2
set SVNLOOK="D:\Program Files\csvn\bin\SVNlook.exe"

rem Make sure that the log message contains some text.
%SVNLOOK% log -t %TXN% %REPOS% | FindStr [a-zA-Z0-9]
IF %ERRORLEVEL% EQU 0 GOTO OK
echo Your commit has been blocked because you didn't provide a log message  1>&2
echo Please write a log message describing the purpose of your changes and 1>&2
echo then try committing again. -- Thank you 1>&2 
exit 1

:OK

Rem Check log length.
%SVNLOOK% log -t %TXN% %REPOS% | FindStr ........ > nul
IF %ERRORLEVEL% EQU 0 GOTO OK1
echo You must input reversion log, and not less than 8 characters! 1>&2
exit 1

:OK1

Rem Check log content.
%SVNLOOK% log -t %TXN% %REPOS% | FindStr /C:"Type commit message here…" > nul
IF %ERRORLEVEL% GTR 0 GOTO OK2
echo You must input reversion log, excluded 'Type commit message here…' 1>&2
exit 1

:OK2


rem All checks passed, so allow the commit.
exit 0


```