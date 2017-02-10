## Java

For Java project add in build.gradle file:

```groovy
dependencies {
    compile 'com.github.marcinmoskala.activitystarter:activitystarter:0.10'
    annotationProcessor 'com.github.marcinmoskala.activitystarter:activitystarter-compiler:0.10'
}
```

Also, while library is located on JitPack, remember to add on module build.gradle (unless you already have it):

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

Or in your project build.gradle:


```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

## Kotlin

For Kotlin project add in build.gradle file:

```groovy

kapt {
    generateStubs = true
}

dependencies {
    compile 'com.github.marcinmoskala.activitystarter:activitystarter:0.10'
    kapt 'com.github.marcinmoskala.activitystarter:activitystarter-compiler:0.10'
}
```


Also, while library is located on JitPack, remember to add on module build.gradle (unless you already have it):

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

Or in your project build.gradle:


```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```