# 1.1  java的三大特性有哪些，怎么理解
## 对象：
   * java中的对象是包含属性和方法的一个整体。它是封装了对象的属性。将一个东西抽象成一个对象，其中包含了它所拥有的属性，行为。例如一个人，抽象为一个对象，那么它就会有 
     年龄、身高、性别等属性，行为则是有读书、唱歌各种各项的行为，主要是看在什么场景下是一类什么样的人。这是一个抽象的过程。
## java对象的三大特性，封装、继承、多态。
   1.封装
     封装就是将就是将事务抽象成类，将属性、行为包装起来的过程。
   2. 继承
      继承的作用是无需重写编写新的代码，就能实现对原有代码功能的复用。并且可以重写原有类的功能。
      * 继承的方式：
        类继承类：支持单个继承，不能继承多个类，因为如果两个父类中有相同的方法，子类不重写父类功能，使用父类功能，可想而知，子类也不知道具体是复用的哪个父类的功能，所以 
                不支持多继承。
        接口继承接口:因为接口中没有实现，无论是认为继承的是哪个接口，都可以，所以接口可以支持多继承。
        这里需要注意，类和接口是不同的，抽象类和接口也是不同的，抽象类中可以有抽象方法，也可以有非抽象的方法，这也是接口和抽象类不同的地方，从某种意义上讲，接口中只有  
        抽象方法。
   3.多态
     * 不同子类（继承父类、实现接口）调用相同的方法，产生不同的效果
    
# 1.2 容器的框架图
     Collection--》list、set、queue
     List--》Vector、ArrayList、LinkedList
     set--》HashSet、TreeSet、LinkedHashSet。
     Map--》HashMap、LinkedHashMap、HashTable、TreeMap
     Iterator-->Collection
     Utilties-->Collections  Arrays
# 1.2  ArrayList 和linkedList有什么区别
    * ArrayList 底层是基于数组的，LinkedList底层是基于链表的。
    

# 1.3  volatile 有什么作用
# 1.4  synchroized 是如何实现的，锁升级优化是怎样的过程
# 1.5  lock 包含哪些锁，实现原理是什么，与synchrioized有什
# 1.6  重写equal 为什么要重写hashcode
# 1.7  hashMap和hashTable有什么区别
# 1.8  hashMap 的put的过成
# 1.9  集合中为什么要有迭代器
# 1.10  concurrentHashMap的底层结构
# 1.11  concurrentHashMap 与HashTable的区别
# 1.12  hashMap的长度为什么是2的幂次。
# 1.13  HashSet如何检查重复。
# 1.14  jdk 1.8 做了哪些优化
# 1.15  线程池
## 作用
## 核心参数
## 过程
  