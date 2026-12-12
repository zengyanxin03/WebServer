# WebServer

基于Linux的轻量级高并发 HTTP 服务器

### 压力测试

在关闭日志后，使用Webbench对服务器进行压力测试，对listenfd和connfd分别采用LT和ET模式，测试上万的并发连接，如图是测试结果。
<img width="1802" height="658" alt="image" src="https://github.com/user-attachments/assets/29f65ce6-ee0a-44d6-9b4b-4eb67d44424e" />

### 快速运行

服务器测试环境

- Ubuntu版本22.04
- MySQL版本8.0

浏览器测试环境

- Windows\Linux均可
- Edge/Chrome/FireFox等浏览器

测试前需要建立数据库表

```sql
// 建立yourdb库
create database yourdb;

// 创建user表
USE yourdb;
CREATE TABLE user(
    username char(50) NULL,
    password char(50) NULL
)ENGINE=InnoDB;

// 添加数据
INSERT INTO user(username, password) VALUES('name', 'password');
```

修改main.cpp中的数据库初始化信息

```c++
//数据库登录名,密码,库名
string user = "root";
string passwd = "root";
string databasename = "yourdb";
```

运行build.sh文件

```
sh ./build.sh
```

启动server

```bash
./server -p 9007 -l 1 -m 0 -o 1 -s 10 -t 10 -c 1 -a 1
```

- 端口9007
-  异步写入日志
-  使用LT + ET组合
-  使用优雅关闭连接
-  数据库连接池内有10条连接
-  线程池内有10条线程
-  关闭日志
-  Reactor反应堆模型

浏览器端

```bash
ip:9007
```

登录用户名：user

密码：1234

### 代码统计

<img width="1132" height="522" alt="image" src="https://github.com/user-attachments/assets/92817685-3af9-46c4-bccf-7c499cf98fe8" />

