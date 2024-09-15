![](https://imgur.com/ncaIdCm.png)
--
* You can use PremiumPointsAPI to hook your plugin into it.<br>
* This API is good to use since `org.black_ixx`'s API (_original creator_) is proxied in `dev.padrewin`.<br>
* This meaning that, if you change PremiumPoints plugins, there are NO changes in how other plugins will work with PremiumPoints. (_nothing will break_)

## MAVEN

### Add to `pom.xml` as **dependency**.
```pom.xml
<dependency>
  <groupId>dev.padrewin</groupId>
  <artifactId>PremiumPoints</artifactId>
  <version>LATEST_VERSION</version>
</dependency>
```
- check latest API version [**here**](https://github.com/padrewin/PremiumPoints/releases)

### Add to `pom.xml` as **repository**.
```pom.xml
<repository>
   <id>com.github.padrewin</id>
   <url>https://maven.pkg.github.com/padrewin/PremiumPoints</url>
</repository>
```