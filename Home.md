# zmock使用指导

## 安装部署与配置说明
### 部署tomcat版本
 * 将打包好的zmock.war更名为ROOT.war
 * 将ROOT.war放在tomcat的webapps目录下面
 * 启动tomcat
### 部署sprint boot版本
 * 将打包好的zmock-1.0.jar放到服务器
 * 执行```java -jar zmock-1.0.jar``` 启动, 如果要后台执行，可以执行```nohup java -jar zmock-1.0.jar &```
 * 可以自定义配置文件启动```java -jar -Dspring.config.location=application.properties zmock-1.0.jar ```

### 配置文件
修改配置文件`application.properties`指定mock配置文件存储目录

`data.dir=/data/zmock`

## 基本使用指导
1. 接口按规则返回不同报文
2. 接口根据请求内容返回
3. 接口根据请求URL内容返回
4. 内置变量示例
