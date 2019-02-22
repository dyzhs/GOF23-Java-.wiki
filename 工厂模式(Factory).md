# 工厂模式要点:
* 简单工厂模式（静态工厂模式）
这种方式违反了开闭原则，但是用的多。
* 工厂方法模式
不修改已有类的前提下，通过新增新的工厂类实现扩展
* 抽象工厂模式
不可以增加产品类，但是可以增加产品族

# 应用场景
1. JDKzhongCalendar的getInstance方法
1. JDBC中connection对象的获取
1. Hibernate中SessionFactory创建session
1. spring中IOC容器管理创建bean对象
1. XML解析时的DocumentBuilderFactory创建解析器对象
1. 反射中Class对象的newInstance()
等等