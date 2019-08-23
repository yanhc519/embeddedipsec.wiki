Welcome to the embeddedipsec wiki!

实现了隧道模式，没有实现传送模式;
实现了ipsec，没有实现ike，但为ike预留了接口。

代码结构很简单，
ipsec.c是主函数，但不知道应该在哪儿调用？

ah.c, esp.c，主要完成ah和esp的封装和解析

sa.c主要完成sad, spd两个数据库的管理, sad security association database
spd security policy database

剩下的有几个加密的功能，md5, sh1, des.

还有一个工具包util.c