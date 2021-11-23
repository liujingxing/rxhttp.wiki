# 1、相同点

ksp、kapt、annotationProcessor都是注解处理器，用于在编译期间，查找相关注解，生成相关代码

# 2、不同点

- `annotationProcessor`仅会检索Java代码，且没有用到注解时，不会工作

- `kapt`会检索kotlin/java代码，但kotlin的一些专有属性拿不到，如`const`关键字、伴生对象等在代码层面无法判断，同样的，没有用到注解时，不会工作

- `ksp`则是最新的注解处理器，编译速度号称是`kapt`的2倍有余，切完全弥补了`kapt/annotationProcessor`的缺陷，但纯Java项目用不了，必需要集成kotlin


# 3、如何选择

如果你要项目未集成kotlin，那没得选，只能用`annotationProcessor`, 如果集成了kotlin, 则可以选择`ksp`或`kapt`, 但`ksp`弥补了`kapt`的缺陷，且编译速度更快，肯定就选择`ksp`，`kapt`是时候退出历史舞台了




