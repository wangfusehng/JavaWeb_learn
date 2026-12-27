# javaweb-01-maven

基于 JDK 21、Maven WAR 和 Tomcat 11 的 JavaWeb 学习项目。

## 在 IDEA 中启动

1. 打开父目录 `JavaWeb_learn`，在 Maven 工具窗口中重新加载 `javaweb-01-maven/pom.xml`。
2. 选择运行配置 `Tomcat11`。在 `Run → Edit Configurations → Tomcat11 → Deployment` 中，已配置 `javaweb-01-maven:war exploded`，Application context 为 `/javaweb-01-maven`。
3. 运行前会执行 Build 和 Build Artifacts。点击运行后访问 <http://localhost:8080/javaweb-01-maven/>。

如果 IDEA 尚未显示磁盘中的配置，关闭项目后重新打开 `JavaWeb_learn`，再重新加载 Maven。

在 `File → Project Structure → Artifacts` 中可以查看 WAR exploded；在 `Modules → javaweb-01-maven → Web` 中可以查看 Web 根目录 `src/main/webapp`。

## 命令行打包

在本目录执行 `mvn package`，生成 `target/javaweb-01-maven.war`，可部署到 Tomcat 的 `webapps` 目录。

## 目录与依赖

- `src/main/java`：Java 代码。
- `src/main/resources`：配置文件。
- `src/main/webapp`：JSP、HTML、CSS 等 Web 资源。
- `src/main/webapp/WEB-INF/web.xml`：Web 应用配置。

Tomcat 11 使用 Jakarta Servlet 6.1，编写 Servlet 时使用 `jakarta.servlet.*`。Servlet API 的 Maven scope 为 `provided`，由 Tomcat 在运行时提供。

原先的报错由以下配置共同造成：POM 没有声明 WAR 打包、缺少 Web 资源目录、IDEA 仅有 JAR artifact，且 Tomcat 的 Deployment 列表为空。
