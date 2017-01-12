## 最后选择MySQL为数据库，Spring MVC作为Java开发框架。具体分析如下：

## 阿里云数据库支持的四种主流数据库：MySQL 、SQL Server、PostgreSQL、PPAS

MySQL：1、阿里巴巴、Facebook、Google等大型网络公司采用。MySQL能灵活的构建成熟的大规模数据库集群，阿里巴巴经过双11高并发、大数据量的考验，MySQL拥有优良的性能和吞吐量。2、2016数据库流行度排名第二。3、阿里巴巴、网易Java后端基本要求MySQL／Oracle数据库。

SQL Server：1、SQL Server 自带的 Management Studio 管理软件内置了大量图形工具和丰富的脚本编辑器。2、2016数据库排名第三。

PostgreSQL：1、全球最先进开源数据库，它的优点主要集中在对 SQL 规范的完整实现以及丰富多样的数据类型支持（JSON 数据、IP 数据和几何数据等，大部分商业数据库都不支持）。2、2016数据库排名第四。

PPAS：是一个稳定、安全且可扩展的企业级关系型数据库，基于全球最先进的开源数据库 PostgreSQL，并在性能、应用方案和兼容性等方面进行了增强，提供直接运行 Oracle 应用的能力。




## 框架：Spring MVC、iBATIS、Struts、hibernate

Spring MVC：1、适用于任何Java应用 ，是一个分层架构，由7个定义良好的模块组成。2、目前最引人注目的是 控制反转（IOC ＝Inverse Of Control）依赖注入（DI ＝Dependence Injection）的设计思想，将对象生成的控制权由修改不方便的源代码转变成修改相对方便的配置文件与几乎不进行修改的框架进行。3、Spring是一种协调对象间互相调用的解决方案，可以让对象之间的调用解除紧耦合，大大方便了编程，提高程序的可伸缩性。4、在拥抱完整的MVC框架后，Spring不断发展变化，现在已经成为面向Internet应用程序的全面Java框架，为软件工程师提供了用于Web应用程序开发的强大的工具包和针对安全项目的应用程序配置。5、框架使用排名第一。6、阿里巴巴职位需求。

Struts2：1、MVC框架技术成熟。2、Struts最大的缺点就是不够灵活。3、排名第二

iBatis：1、最大优点是可以后效控制sql发送数目，对于具体数据操作，Hibernate会自动生成SQL语句，而iBatis要求开发者编写具体SQL语句


hibernate：1、Hibernate只要对原有代码做一些微小的改动就可以帮助你和任何数据库进行通信，它弥补了对象和关系之间的差距。尽管Hibernate的优势很多，但是它不允许多个插入，不支持JDBC的一些查询，不适用于表比较少的小规模项目。2、排名第三