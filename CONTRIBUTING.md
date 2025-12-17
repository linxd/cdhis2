# 贡献指南（CONTRIBUTING.md）

欢迎你参与 **CDHIS2（中国本地化 DHIS2 开源项目）**！

本项目由 **四川省卫生信息学会** 指导，依托开放、协作、可持续的开源社区模式，面向中国医疗卫生行业开展长期本地化与行业化实践。我们真诚欢迎来自医疗卫生、信息化、科研、教育和产业界的参与者。

---

## 一、我们欢迎哪些贡献

你不需要是资深程序员，也可以成为重要的贡献者。以下所有形式的贡献都同样重要：

### 1️⃣ 代码贡献

* Bug 修复
* 性能优化
* 中国本地化增强功能
* 行业通用模块（如公共卫生、医共体、科研管理等）
* 与国内系统的集成适配（标准、接口、中间件）

### 2️⃣ 文档与知识贡献

* 官方文档与界面术语的中文翻译与校对
* 本地化部署、运维与实践指南
* 行业应用案例与实施经验总结
* 培训教材、课程大纲、教学示例

### 3️⃣ 行业实践与应用

* 医疗机构、疾控机构、医共体应用案例
* 区域卫生信息平台建设经验
* 政策、标准与业务模式研究成果
* 专病库、科研数据库建设实践

### 4️⃣ 社区与生态建设

* 组织或参与技术交流、培训、研讨会
* 帮助新用户答疑、引导
* 推动高校、医院、企业参与社区
* 宣传和推广 CDHIS2 项目

---

## 二、参与方式概览

你可以通过以下方式参与项目：

* 提交 Issue（问题、建议、需求）
* 提交 Pull Request（代码或文档）
* 参与文档翻译与维护
* 参与社区讨论与技术交流
* 参与培训、课题研究和联合创新

项目仓库托管于 **Gitee**（国内优先），同时保持与上游 DHIS2 社区的良好协作关系。

---

## 三、提交 Issue 指南

在提交 Issue 前，请尽量：

1. 搜索是否已有相同或类似 Issue
2. 明确 Issue 类型：

   * 🐞 Bug 报告
   * 💡 功能建议
   * 📖 文档改进
   * 🇨🇳 本地化需求
   * 🏥 行业应用需求

### Issue 建议包含以下信息

* 使用的 DHIS2 / CDHIS2 版本
* 部署环境（操作系统、数据库、Docker 等）
* 问题或需求的详细描述
* 复现步骤（如适用）
* 期望行为与实际行为

---

## 四、代码贡献流程（Pull Request）

### 1️⃣ Fork 与分支策略

* 从主仓库 Fork 到你的个人或组织空间
* 基于 `develop` 或指定特性分支开发
* 避免直接在 `master/main` 分支开发

### 2️⃣ 开发原则

* 尊重 DHIS2 Core 的整体架构与设计理念
* 本地化增强应尽量 **模块化、可配置、可选用**
* 避免硬编码中国特定业务逻辑到核心通用模块
* 保持代码清晰、可读、可维护

### 3️⃣ 提交规范

* Commit 信息清晰、简洁（建议中英文）
* 一个 PR 尽量只解决一个问题或一个特性
* 提供必要的说明、截图或文档更新

### 4️⃣ 审核与合并

* PR 将由 Maintainer 或技术委员会成员评审
* 可能会要求修改或补充说明
* 通过后合并到相应分支

---

## 五、文档与翻译贡献规范

* 中文表述力求 **专业、准确、易读**
* 术语尽量与国家卫生健康相关标准保持一致
* 重要术语建议在文档中保持前后一致
* 如涉及官方英文原文，请注明来源

---

## 六、知识产权与许可

* 本项目遵循 **BSD 3-Clause License**
* 提交的代码、文档和其他内容，视为你同意在该许可证下发布
* 请确保你的贡献为原创，或你拥有合法的再分发权利
* 不得提交包含敏感信息、患者隐私或违规内容的材料

---

## 七、行为准则（简要）

我们致力于建设一个 **专业、开放、包容、互相尊重** 的社区环境：

* 尊重不同背景与观点
* 理性讨论，避免人身攻击
* 鼓励建设性反馈
* 遵守学会及社区的相关规范

完整行为准则请参见 `CODE_OF_CONDUCT.md`（如已提供）。

---

## 八、成为 Maintainer 或核心成员

如果你：

* 长期、持续参与项目
* 在某一领域（技术、行业、文档）有稳定贡献
* 认同项目的开源理念与治理规则

你可以被推荐成为：

* **Maintainer**（模块维护者）
* **核心贡献者（Core Contributor）**

具体机制请参考 `GOVERNANCE.md`。

---

## 九、联系方式与社区

* 本地社区论坛：
  [http://fw.scwjxx.cn:10008/zh-hans/ops/scdhis2](http://fw.scwjxx.cn:10008/zh-hans/ops/scdhis2)
* 项目 Issue 与代码仓库：Gitee（CDHIS2）
* 学术与行业活动：四川省卫生信息学会相关会议与培训

---

## 致谢

感谢每一位贡献者的时间、经验与热情。

> **开源不是少数人的代码，
> 而是一群人的长期协作。**

期待你的加入，共同推进中国医疗卫生信息化的开放、规范与可持续发展。

---

## 附录：官方 DHIS2 Core 贡献与开发说明（同步保留）

> 以下内容整理自 **DHIS2 Core 官方贡献指南**，用于方便开发者在 CDHIS2 项目中进行源码构建、调试与贡献。在不与本地化约定冲突的前提下，与上游 DHIS2 保持一致。

### 官方贡献指南

请先阅读 DHIS2 官方贡献指南：
🔗 [https://developers.dhis2.org/community/contribute](https://developers.dhis2.org/community/contribute)

---

### 本地开发环境要求

在本地运行和开发 DHIS2，需要以下软件环境：

* **Java 17**
* **Maven**
* **Node.js ≥ v20**（用于前端 Web 应用打包）
* **Apache Tomcat**

---

### Fork 与代码获取

1. 前往官方仓库并 Fork：
   🔗 [https://github.com/dhis2/dhis2-core](https://github.com/dhis2/dhis2-core)

2. 克隆代码仓库：

```bash
git clone git@github.com:dhis2/dhis2-core.git
```

> 在 CDHIS2 项目中，建议基于 **官方主线版本** 同步后，再开展本地化增强或行业扩展开发。

---

### 构建与安装

进入仓库目录，执行 Maven 构建：

```bash
mvn clean package --file dhis-2/pom.xml -DskipTests
```

构建完成后，将生成可直接部署的 WAR 包：

```text
./dhis-2/dhis-web-server/target/dhis.war
```

---

### 本地运行（Tomcat）

1. 将 WAR 包部署到 Tomcat：

```bash
cp dhis.war /opt/tomcat/webapps
```

2. 设置 `DHIS2_HOME` 目录：

```bash
export DHIS2_HOME=~/dhis2_home
```

该目录用于存放 `dhis.conf` 配置文件（数据库、系统参数等）。

---

### 使用 H2 内存数据库（快速启动）

在 `$DHIS2_HOME/dhis.conf` 中配置以下内容，可快速启动测试环境：

```properties
connection.dialect = org.hibernate.dialect.H2Dialect
connection.driver_class = org.h2.Driver
connection.url = jdbc:h2:./database/dhis2;AUTO_SERVER=TRUE;DB_CLOSE_ON_EXIT=FALSE
connection.username = sa
connection.password =
```

也可以直接下载示例配置文件：

```bash
wget -O $DHIS2_HOME/dhis.conf \
https://gist.githubusercontent.com/vanakenm/87b729fbf78ec52ca4c5da7856c62584/raw/9554680c8ab62d7f2bbecc3847406fa17d551a2e/dhis.conf
```

---

### 启动与访问

启动 Tomcat 后，访问：

```
http://localhost:8080/dhis
```

默认登录账号：

* 用户名：`admin`
* 密码：`district`

---

### 使用 Docker 构建与运行（推荐）

对于不希望在本地安装 Java / Maven / Tomcat 的开发者，推荐使用 Docker：

* 支持任意操作系统
* 环境一致、易于复现
* 更适合集成测试与教学演示

请参考项目 README 或官方 Docker 文档：

🔗 [https://github.com/dhis2/docker-deployment](https://github.com/dhis2/docker-deployment)

---

### 与 CDHIS2 本地化开发的关系说明

* 上述流程主要适用于 **DHIS2 Core 主线开发**
* CDHIS2 项目在此基础上：

  * 增加中文化、本地化适配
  * 增加行业插件、配置模板与实践示例
  * 引入学会治理与社区协作机制

我们鼓励：

> **在 CDHIS2 中沉淀的通用能力，持续向上游 DHIS2 社区回馈。**

---

如你是首次参与 DHIS2 / CDHIS2 开源项目，建议优先从以下贡献开始：

* 文档翻译与校对
* 中文术语与业务模型完善
* 示例配置与行业模板整理
* Issue 复现、问题说明与改进建议
