# 目录结构

## Application

### 目录说明

* Common(通用文件)
* AppName(应用名字)
	* Adapter(适配器)
	* Command(命令)
	* CommandHandler(命令处理器)
	* Controller(应用服务层)
	* Model(领域模型)
	* Repostiroy(仓库)
	* Translator(翻译器)
	* View(视图层)

#### Adapter

这层主要存放适配器, 我们抽象访问方式为一个适配器, 如:

* mysql适配器
* 接口适配器
* ...

根据需求添加自己对一个领域模型的适配器.

### Command

命令, 这里存放所有抽象用户操作的命令

### CommandHandler

命令处理器.

### Controller

应用服务层.

### Model

领域模型, 这里存放领域模型, 所有业务逻辑属于:

* 领域模型
* 领域服务

### Service

领域服务, 如果业务逻辑同时涉及到多个领域模型. 使用领域服务.

### Repostory

仓库, 在仓库我们使用**代理模式**代理**具体的Adapter**, 所有对存储的访问需要通过仓库来使用, 而不是直接和**具体的Adapter**交互.

### Translator

翻译器, 翻译每个适配器的数据. 每个数据来源由:

* 适配器
* 翻译器

还原成我们内部的**领域模型**.

### View

视图, 接口的视图层呈现.