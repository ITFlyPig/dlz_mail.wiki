##大大懒猪邮件系统：
运行邮件系统步骤：
1、在mysql中执行sql文件夹下的两个sql文件，创建系统运行所必要的数据库表
2、修改conf文件夹下的db.properties内容，将刚刚运行sql文件的数据库、用户名和密码填入
3、在mail文件夹下执行java -jar dlz_mail.jar & 命令

####说明：
1、files文件夹：
用来存储查询sql后生成的excel文件。

2、每次修改邮件任务后必须更新一下conf/execute_sql.properties文件的内容，然后保存，这样就能触发系统去查询新添加的有件任务。

