    set JAVA_HOME=C:\Program Files (x86)\Java\jdk1.6.0_10  
    set APP_HOME=C:\Program Files (x86)\ExportUploadFiles\build\File  
    set path=%JAVA_HOME%\bin  
    set CLASSPATH=.;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar;%APP_HOME%\upload.jar;
    %APP_HOME%\ant.jar;%APP_HOME\jakarta-commons-oro.jar  
    java -version  
    java com.imc.file.upload.FileUpload