# 1.1  java的三大特性有哪些，怎么理解
1. ## 对象：
   * java中的对象是包含属性和方法的一个整体。它是封装了对象的属性。将一个东西抽象成一个对象，其中包含了它所拥有的属性，行为。例如一个人，抽象为一个对象，那么它就会有 
     年龄、身高、性别等属性，行为则是有读书、唱歌各种各项的行为，主要是看在什么场景下是一类什么样的人。这是一个抽象的过程。
1. ## java对象的三大特性，封装、继承、多态。
   ### 1.封装
     封装就是将就是将事务抽象成类，将属性、行为包装起来的过程。
   ### 2. 继承
      **继承的作用是无需重写编写新的代码，就能实现对原有代码功能的复用。并且可以重写原有类的功能。**
      * 继承的方式:
         * 类继承类:支持单个继承，不能继承多个类，因为如果两个父类中有相同的方法，子类不重写父类功能，使用父类功能，可想而知，子类也不知道具体是复用的哪个父类的功能，所以不支持多继承。
         * 接口继承接口:因为接口中没有实现，无论是认为继承的是哪个接口，都可以，所以接口可以支持多继承。
        这里需要注意，类和接口是不同的，抽象类和接口也是不同的，抽象类中可以有抽象方法，也可以有非抽象的方法，这也是接口和抽象类不同的地方，从某种意义上讲，接口中只有  
        抽象方法。
        * 抽象类：抽象类必须有abstract修饰.里面如果包含抽象方法，必须也由abstract修饰，如果方法是abstract，那么类也必须是抽象类。抽象类不能由new创建对象。子类继承抽象父类，子类必须覆盖所有父类的抽象方法，否则子类也必须是抽象类。抽象类中如果所有的方法都是非抽象的，这样做的目的仅仅是该对象不能创建。
    ### 3.多态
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
# 1.16 值传递，引用传递
* `背景:今天在开发的过程中，遇到一个问题，一个变量在方法外定义为空，然后通过参数传递到方法里面，方法里面对对象进行赋值，方法结束后，这个对象还是空，java传递不是引用传递吗，为什么方法里面进行赋值不生效呢，如此，便进行一番探讨。`
* `原理:java方法对象在方法中传递的时候，传递的是对象的地址，而方法体里面的对象会新建一个临时的对象，将这个对象的地址赋值为参数中对象的地址，如此，如果方法中对象的地址变了，那么其实是不影响参数中的地址的，只有他们都指向同一个地址的时候，方法体重临时对象的属性变了，那么，参数中的对象的属性也随之改变，因为他们指向的同一个对象，所以，一个改变另外一个也跟着改变了，所以，理解了这个原理，对于相对于各种的变形，也就理解了相应的正确结果。`
* `其中，基本类型传递的是值，复杂类型传递的是地址，传递的的值的话，方法体中临时变量是将参数中值赋值给自己，传递的是地址的话，就看是否是同一个地址的修改，从这个角度去推断是否改变`
* 例如1：
`int num=0；`
`public void change(int num){num=0;}`
`change(num);num 的值不变`
* 例如2：
`String str="hello";`
`public void change(String str){str="world";}`
`change(str);//str 不变，因为String是不可变的，所以方法中的str是一个新地址对象，和原本字符串没有关系`
* 例如3:
`StringBuilder strBuilder=new StringBuilder("hello");`
`public void change(StringBuilder strBuilder){strBuilder.append("world");}`
`change(strBuilder);//strBuilder 变了，因为他们操作的是同一个地址的一个对象，对象的值变了。`
* 例如4:
`StringBuilder strBuilder=new StringBuilder("hello");`
`public void change(StringBuilder stringBuilder){stringBuilder=new StringBuilder("world");}`
`change(strBuilder);//strBuilder 不变，因为方法体中的临时变量是一个新的对象地址，是新的对象地址的值变了，所以不影响方法体外的对象的值，因为不是同一个地址，即不是同 一个对象。`
* `关于数组，数组也是引用对象，所以也是地址，如果重新赋值，那么是不同的新的对象，如果不重新赋值，那么就是原来的对象地址上修改。`
`关于临时变量这一说法可能不是很准确，其实是方法内一个变量是实参的一个副本形参，jvm中，每个方法的都是一个栈帧，方法中的局部变量和参数都存在栈帧中，随着方法的进入入栈，方法退出出栈。`
  