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
1. [接口根据mock规则返回不同报文](https://github.com/bocy/zmock/wiki/%E6%8E%A5%E5%8F%A3%E6%8C%89%E6%8C%87%E5%AE%9A%E8%A7%84%E5%88%99%E8%BF%94%E5%9B%9E)
2. [接口根据请求内容返回](https://github.com/bocy/zmock/wiki/%E6%A0%B9%E6%8D%AE%E8%AF%B7%E6%B1%82%E8%BF%94%E5%9B%9E%E5%8A%A8%E6%80%81%E6%95%B0%E6%8D%AE)
3. [脚本内置变量与使用](https://github.com/bocy/zmock/wiki/%E8%84%9A%E6%9C%AC%E5%86%85%E7%BD%AE%E5%8F%98%E9%87%8F%E4%B8%8E%E6%96%B9%E6%B3%95)

