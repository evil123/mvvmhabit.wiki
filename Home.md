Welcome to the mvvmhabit wiki!

 快速搭建mvvm矿建直接使用

在根目录中加入

allprojects {
    repositories {
        google()
        jcenter()
        maven { url "http://maven.aliyun.com/nexus/content/groups/public/" }
        mavenCentral()
        maven { url 'https://jitpack.io' }
        maven{url "https://raw.githubusercontent.com/evil123/mvvmhabit/master"}
    }
}

 在需要的地方引入依赖
 api 'me.goldze.mvvmhabit:mvvmhabit:1.1.0'




