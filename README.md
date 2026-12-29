# 图书馆预约占座系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50829) · [GitHub](https://github.com/ouyangxiaobai/library-seats-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/library-seats-ssm)

项目以阅览室、座位和预约记录为主线，同时管理学生、教师、权限和公告。原目录未附数据库，公开版使用同系列 LibrarySeats 工程的空表结构。两版的 19 份 MyBatis 配置与映射文件逐一比对一致。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 阅览室座位分布

![阅览室座位分布](docs/1.png)

### 系统登录

![系统登录](docs/2.png)

### 统计分析

![统计分析](docs/3.png)

### 公告编辑

![公告编辑](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 18 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_library_seats CHARACTER SET utf8mb4;
USE db_library_seats;
SOURCE schema.sql;
~~~

## 部署应用

将项目导入为动态 Web 工程，添加 src 到构建路径，将 WebContent 设为 Web 根目录。在 [配置文件](src/config.properties) 填写 USERNAME 与 PWS，检查 URL 指向独立的测试库。建议使用 Windows 下不区分表名大小写的 MySQL 实例，映射中 Illegal 与表名 illegal 大小写不一致。旧版 UEditor 服务端上传和外部应用插件已移除，仅演示文本编辑。登录入口为 /LibrarySeats/login.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/LibrarySeats`，访问 `http://localhost:8080/LibrarySeats/`。请勿将本机数据库口令提交到仓库。

## 功能检查

先准备角色、菜单及其授权关系，再建立本地账号。新增师生账号的初始口令已改为随机值，使用前需在本地重设。录入阅览室和座位，用测试账号预约，核对座位图及预约记录。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
activation.jar
aopalliance.jar
apache-mime4j-0.6.jar
asm.jar
aspectjrt.jar
aspectjweaver.jar
cglib-2.1.3.jar
cglib-nodep-2.1_3.jar
commons-beanutils-1.8.0.jar
commons-codec-1.9.jar
commons-collections-3.2.1.jar
commons-dbcp-1.4.jar
commons-fileupload-1.3.1.jar
commons-httpclient-3.0.1.jar
commons-io-2.4.jar
commons-lang-2.4.jar
commons-logging-1.1.1.jar
cssparser-0.9.5.jar
dsn.jar
ezmorph-1.0.4.jar
gimap.jar
iText-2.1.1.jar
imap.jar
jackson-all-1.6.2.jar
jackson-core-asl-1.6.2.jar
jackson-mapper-asl-1.6.2.jar
jcommon-1.0.13.jar
jfreechart-1.0.10-experimental.jar
jfreechart-1.0.10-swt.jar
jfreechart-1.0.10.jar
jmf.jar
jsf-api.jar
jsf-impl.jar
json-lib-2.2.1-jdk15.jar
json.jar
jstl-1.2.jar
junit.jar
log4j-1.2.15.jar
mail.jar
mailapi.jar
mybatis-3.0.2.jar
mybatis-spring-1.0.0-RC2.jar
mysql-connector-java-8.0.11.jar
nekohtml-1.9.14.jar
org.springframework.aop-3.0.5.RELEASE.jar
org.springframework.asm-3.0.5.RELEASE.jar
org.springframework.aspects-3.0.5.RELEASE.jar
org.springframework.beans-3.0.5.RELEASE.jar
org.springframework.context-3.0.5.RELEASE.jar
org.springframework.context.support-3.0.5.RELEASE.jar
org.springframework.core-3.0.5.RELEASE.jar
org.springframework.expression-3.0.5.RELEASE.jar
org.springframework.jdbc-3.0.5.RELEASE.jar
org.springframework.transaction-3.0.5.RELEASE.jar
org.springframework.web-3.0.5.RELEASE.jar
org.springframework.web.servlet-3.0.5.RELEASE.jar
poi-3.6-20091214.jar
poi-ooxml-3.7-20101029.jar
poi-ooxml-schemas-3.7-20101029.jar
pop3.jar
sac-1.3.jar
serializer-2.7.1.jar
servlet.jar
smtp.jar
swtgraphics2d.jar
ueditor-1.1.1.jar
xalan-2.7.1.jar
xercesImpl-2.9.1.jar
xml-apis-1.3.04.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
