# 3.1  redis 是用来做什么的，有什么优势
# 3.2  redis为什么快
# 3.3  redis的io模型是什么
# 3.3  redis支持多线程吗
# 3.3  redis 如何保证高可用
# 3.4  redis 的主从复制是如何实现的
# 3.5  redis的哨兵模式的作用是什么
# 3.6 redis 的主观下线是是什么意思
# 3.7 redis的客观下线是什么
# 3.8 redis的选主是什么实现的
# 3.9 redis的故障转移的过程是怎样的。
# 3.10 redis 不持久化会有什么问题
# 3.11 redis的持久化方式有哪些
# 3.12  rdb和aof的优缺点
# 3.13  rdb和aof 如何选择
# 3.14  redis 的集群是如何实现的
# 3.15  redis的一致性hash是什么意思，怎么实现。
# 3.16  redis 的五种数据结构是什么，分别适用于什么场景
## String
## List
### 常用的方法
    1. 删除指定元素
       > redis命令：
            lrem key count value :标识从list中移除和value值相同的元素，redis里面值相同就是字符串的比较？
            ``count的含义：
                         >0标识从列表头头开始比较，移除count个和value相同的元素；
                         <0标识是从列表尾开始比较，移除count绝对值个和value相同的元素；
                         =0标识查找所有的和value相同的元素（无所谓从头还是尾，效果相同）
        >java方法
         lrem(key, count, value);
## Hash
## Set
## ZSet
# 3.17  redis的底层数据结果
# 3.18  redis和其他相比较有什么优缺点
# 3.19  什么会导致redis慢
# 3.20  redis的事务是如何实现的
# 3.21  redis过期数据是如何从内存中删除
# 3.12  redis的淘汰策略