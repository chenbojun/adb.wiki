# Adb常用命令

## 1、进程操作：
```java
adb shell ps                        //查看进程列表，Process Status

adb shell ps|grep <package_name>    //查看某一程序进程

adb shell ps -x [PID]               //查看指定进程状态

adb shell kill [PID]                //杀死进程

adb shell top|grep <package_name>   //实时监听程序进程的变化
```
## 2、sp文件查看：
```java
cat xxx.xml
```

## 3、数据库查看：

进入databases后：
```java
Sqlite3 database.db
```

sql语法：http://www.runoob.com/sqlite/sqlite-syntax.html

Sql常用命令：http://blog.csdn.net/linchunhua/article/details/7184439

### 4、官方：

https://developer.android.com/studio/command-line/adb.html