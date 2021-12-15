# 1、用法

```java
//对于annotationProcessor，无需依赖任何插件，ksp/kapt选择对应的插件即可
plugins {
    // id 'kotlin-kapt'
    id("com.google.devtools.ksp") version "1.6.0-1.0.2"
}

//让IDE知道ksp生成的kotlin代码
kotlin {
    sourceSets.debug {
        //如果通过productFlavors配置了多渠道，则配置 /../ksp/xxxDebug/kotlin
        kotlin.srcDir("build/generated/ksp/debug/kotlin")
    }
}


//如需要传参数，选择对应的传参方式即可，可混用

//ksp传参方式
ksp {
    arg("rxhttp_rxjava", "3.1.1")
}

//kapt传参方式
kapt {
    arguments {
        arg("rxhttp_rxjava", "3.1.1")
    }
}

//annotationProcessor传参方式，需要在android.defaultConfig标签下使用
javaCompileOptions {
    annotationProcessorOptions {
        arguments = [
            rxhttp_rxjava: '3.1.1', 
        ]
    }
}

dependencies {
    //三选一
    ksp 'com.github.liujingxing.rxhttp:rxhttp-compiler:x.x.x'
    //kapt 'com.github.liujingxing.rxhttp:rxhttp-compiler:x.x.x' 
    //annotationProcessor 'com.github.liujingxing.rxhttp:rxhttp-compiler:x.x.x'
}

```

对于ksp，还可以选择`1.6.10-1.0.2`版本(1.6.10是kotlin版本，1.0.2是ksp的真实版本)，这取决于你本地集成的kotlin版本，`ksp 1.0.1`版本在gradle 7.2以下环境，会编译报错，这是ksp的[bug](https://github.com/google/ksp/issues/723)，该问题在`1.0.2`版本已修复


# 2、相同点

ksp、kapt、annotationProcessor都是注解处理器，用于在编译期间，查找相关注解，生成相关代码

# 3、不同点

- `annotationProcessor`仅会检索Java代码，且没有用到注解时，不会工作；生成的代码在`build/generated/ap_generated_sources`目录下

- `kapt`是Kotlin时代的产物，会检索kotlin/java代码，但kotlin的一些专有属性拿不到，如`const`关键字、伴生对象等在代码层面无法判断，同样的，没有用到注解时，不会工作；生成的代码在`build/generated/source/kapt`目录下

- `ksp`则是最新的注解处理器，编译速度号称是`kapt`的2倍有余，切完全弥补了`kapt/annotationProcessor`的缺陷，但纯Java项目用不了，必需要集成kotlin；生成的代码在`build/generated/ksp`目录下

# 4、如何选择

如果你要项目未集成kotlin，那没得选，只能用`annotationProcessor`, 如果集成了kotlin, 则可以选择`ksp`或`kapt`, 但`ksp`弥补了`kapt`的缺陷，且编译速度更快，肯定就选择`ksp`，`kapt`是时候退出历史舞台了






