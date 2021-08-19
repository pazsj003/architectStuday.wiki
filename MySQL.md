# MySql 基础  
## MySql 体系架构  
**连接组件**  
> **SQL服务器**  
* 连接池-连接缓存下次直接使用  
* 管理工具-备份恢复等  
* SQL接口-SQL命令  
* 解析器-解析SQL命令  
* 优化器-优化  
* 缓存-查询缓存  


`连接层`主要负责连接客服端， 身份认证权限认证  
`Server 层 ` 主要是 查询，SQL 解析优化缓存，缓存被放弃 - 查询必须逐字节匹配， 理想方案是只读    
`存储引擎层` 特点就是其插件式的表存储引擎， 存储引擎是基于表的，好处是根据具体的应用建立不同存储引擎表。   
存储引擎  
* InnoDB   
* MylSAM  -支持地理空间搜索  
* Archive  
* Blackhole  
* CSV  
* Federated  
* Memory  
* NDB 集群  
  
修改存储引擎 mysql> ALTER TABLE mytable ENGINE = InnoDB;  
看我的MySQL 现在已提供什么存储引擎: mysql> show engines;  
`MyISAM Innodb 区别  `  
MyISAM    不支持 主外键 事务 ，表锁，不适合高并发，只缓存索引   
Innodb    支持 主外键 事务， 行锁，适合高并发， 缓存索引跟真实数据  

## MySQL 中的目录和文件  

## MySQL 中的系统库  
## 事务和事务的隔离级别  
* 原子性（atomicity） 要么全部提交成功，要么全部失败  
* 一致性（consistency） 在事务开始之前和事务结束之后数据库中数据的完整性没有被破坏    
* 隔离性（isolation）  一个事务的执行不能被其他事务干扰  
* 持久性（durability） 事务提交就会永久保存在数据库里不会丢失  
  
事务并发引发的问题    严重性来排  脏读> 不可重复读> 幻读
脏读
不可重复读
幻读
SQL 标准中的四种隔离级别  
















