---
title: "Maven 常用命令与打包发布实践"
date: 2025-05-11T20:45:00+08:00
draft: false
ShowLastMod: false
description: "Maven 生命周期、常用命令组合、依赖分析、Profile 多环境打包、多模块构建，以及本地打包时最常踩的几个坑。"
summary: "日常用不到的 Maven 命令都在这，打包出问题时来查。"
categories: ["知识库"]
tags: ["Maven", "Java", "构建"]
keywords: ["Maven", "mvn", "打包", "profile", "依赖冲突"]
---

## 生命周期：一条命令跑完前面所有阶段

Maven 的执行是**按阶段顺序推进**的，走到某一阶段会先把前面的都跑一遍。

```
validate → compile → test → package → verify → install → deploy
```

| 阶段 | 作用 |
|---|---|
| `validate` | 校验项目 |
| `compile` | 编译主代码到 `target/classes` |
| `test` | 跑单元测试 |
| `package` | 打包到 `target/` |
| `verify` | 集成测试、校验 |
| `install` | 装到本地仓库 `~/.m2/repository` |
| `deploy` | 推到远程私服 |

所以 `mvn package` 已经包含了 compile 和 test，不用一条条来。

## 日常最常用的几条

```bash
mvn clean package                      # 清理后打包
mvn clean install                      # 清理后装到本地仓库
mvn clean package -DskipTests          # 打包，编译测试但不跑
mvn clean package -Dmaven.test.skip=true   # 连测试代码都不编译
mvn clean package -U                   # 强制更新 SNAPSHOT 依赖
mvn clean package -o                   # 离线模式
mvn clean package -X                   # DEBUG 日志，排查依赖问题
```

### `-DskipTests` 和 `-Dmaven.test.skip=true` 的区别

这是个高频混淆点：

- `-DskipTests`：**编译**测试代码，只是不执行
- `-Dmaven.test.skip=true`：**连编译**都跳过

什么时候必须用后者？测试类本身编译不过，或者测试依赖没下载下来的时候。

## 依赖分析

依赖冲突是 Maven 项目绕不开的问题，靠这几条定位：

```bash
mvn dependency:tree                         # 依赖树
mvn dependency:tree -Dverbose               # 显示冲突和被省略的
mvn dependency:tree -Dincludes=com.alibaba  # 只看某个 groupId
mvn dependency:list                         # 依赖列表
mvn dependency:analyze                      # 声明了没用 / 用了没声明
mvn dependency:sources                      # 下依赖的源码包
mvn help:effective-pom                      # 合并后的最终 POM
```

> `dependency:tree` 里同一个 artifact 出现两个版本，就是冲突。用 `-Dverbose` 能看到被 Maven 剔除的那个是哪来的。

排查继承关系混乱的 POM（比如父 POM 到底带了什么进来），`help:effective-pom` 是神器——它输出的是所有继承和合并计算完之后的最终结果。

## Profile：多环境打包

一个项目要打给不同环境/不同客户的包，最省事的做法是 Profile。

```bash
mvn clean package -Plocal-wj        # 激活 local-wj
mvn clean package -Pdev,test        # 同时激活多个
mvn clean package -P'!prod'         # 排除某个
mvn help:active-profiles            # 看当前激活了哪些
```

POM 里长这样：

```xml
<profiles>
  <profile>
    <id>local-wj</id>
    <properties>
      <profiles.active>local-wj</profiles.active>
    </properties>
  </profile>
</profiles>
```

然后 `finalName` 里就能用这个变量区分出包名：

```xml
<build>
  <finalName>${project.artifactId}-${profiles.active}</finalName>
</build>
```

我平时的本地打包命令就是：

```bash
mvn clean package -Plocal-wj -Dmaven.test.skip=true
```

## 多模块

```bash
mvn clean install                          # 根目录执行，构建全部
mvn clean install -pl module-api           # 只构建指定模块
mvn clean install -pl module-api -am       # 连同它依赖的模块一起
mvn clean install -pl module-api -amd      # 连同依赖它的模块一起
mvn clean install -rf :module-b            # 从失败处继续
```

`-pl` + `-am` 是最常用的组合。单独 `-pl` 会失败，因为兄弟模块的依赖还没装进本地仓库。

## 跳过各种检查

公司项目常挂一堆插件，临时跳过：

```bash
-DskipTests                        # 跳过测试执行
-Dmaven.test.skip=true             # 跳过测试编译
-Dcheckstyle.skip=true             # 跳过代码检查
-Dmaven.javadoc.skip=true          # 跳过 javadoc
-Dlicense.skip=true                # 跳过 license 检查
-Dspotbugs.skip=true               # 跳过 spotbugs
```

## 打包后的验证

```bash
jar tf target/xxx.jar | head -20        # 看包内容
jar tf target/xxx.jar | grep MANIFEST   # 确认入口
unzip -l target/xxx.jar | wc -l         # 文件数
java -jar target/xxx.jar                # 直接试跑
```

## 常见报错对照

| 报错 | 原因 | 处理 |
|---|---|---|
| `Could not resolve dependencies` | 依赖下不下来 | 加 `-X` 看 URL，检查镜像/网络 |
| `Dependency convergence error` | 版本冲突 | `dependency:tree` 定位 |
| `No compiler is provided` | 跑在 JRE 上 | `JAVA_HOME` 指到 JDK |
| `Unsupported major.minor version` | 编译/目标 JDK 不一致 | 检查 `maven.compiler.*` |
| `OutOfMemoryError` | 堆不够 | `set MAVEN_OPTS=-Xmx2048m` |

## 几个经验

**1. 镜像先配好。** 默认中央仓库在国内慢得离谱，`settings.xml` 里配阿里云能省下大量等待：

```xml
<mirror>
  <id>aliyun</id>
  <mirrorOf>central</mirrorOf>
  <url>https://maven.aliyun.com/repository/public</url>
</mirror>
```

**2. 路径别带中文和空格。** Windows 下这个问题会以各种莫名其妙的方式出现，排查起来极其浪费时间。

**3. PowerShell 里 `-D` 参数建议加引号。** 不加的话参数可能被 shell 拆开：

```powershell
mvn clean package "-Plocal-wj" "-Dmaven.test.skip=true"
```

**4. SNAPSHOT 版本会被缓存。** 别人更新了 SNAPSHOT 依赖，你这边不加 `-U` 是拉不到新的，容易怀疑人生。

**5. 不要手动删 `.m2` 里的东西。** 出问题先 `dependency:purge-local-repository` 针对性地清，整个删掉重新下载可能要好几个小时。
