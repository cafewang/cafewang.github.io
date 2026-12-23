---
title: "Java递归泛型"
date: 2026-12-23 11:45:00 +0800
categories: java
tags: [generics, java]
livecodes: true
---

在阅读grpc-java项目代码的过程中，遇到了一种特殊的泛型形式 - 递归泛型。  
本文将尝试从实例理解这种语法的用途，顺便试一试刚加到博客里的livecodes(一种在线编译器)。

## 奇怪的泛型参数

```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    public static void main(String[] args) {
        System.out.println("This is weird!");
    }
}
```
{: .livecodes }

泛型参数大家应该不陌生，最常见是在容器中使用，表示容器的元素类型不确定，那上面这个类的签名`BaseBuilder<T extends BaseBuilder<T>>`是什么意思呢？粗略理解的话，应该是`BaseBuilder`类需要以某个类型`T`作为参数，而这个`T`必须继承`BaseBuilder<T>`，很奇怪是吧。

## 子类限定
```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    public static void main(String[] args) {
        BaseBuilder<BaseBuilder> trySelf = new BaseBuilder<>();
    }
}
```
{: .livecodes }

我们尝试以`BaseBuilder`自己作为类型参数传入，结果报错了
```
error: type argument BaseBuilder is not within bounds of type-variable T
```

意思是说，类型参数`T`必须满足`extends BaseBuilder<T>`的条件，那我们改成用BaseBuilder的子类

```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    static class SubBuilder extends BaseBuilder<BaseBuilder> {}

    public static void main(String[] args) {
        BaseBuilder<SubBuilder> trySub = new SubBuilder<>();
    }
}
```
{: .livecodes }

哎呀，又报错了，因为我们子类继承的形式不对，我们再改一下
```
error: type argument SubBuilder is not within bounds of type-variable T
```


```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    protected T tryToGetSubType() {
        return (T)this;
    }

    static class SubBuilder extends BaseBuilder<SubBuilder> {
        void helloFromSubBuilder() {
            System.out.println("this is me");
        }
    }

    public static void main(String[] args) {
        BaseBuilder<SubBuilder> trySub = new SubBuilder();
        trySub.tryToGetSubType().helloFromSubBuilder();
    }
}
```
{: .livecodes }

我们调整了子类的声明，并在父类中加了一个方法，返回this指针使用子类类型T强转的结果，可以从结果看到，获取到的类型是子类。也就是说，我们通过子类调用父类的方法，返回的对象仍是子类，这是用于链式调用的场景。 
如果不这么写，写成`BaseBuilder<T extends BaseBuilder>`会怎么样呢？

```java
public class BaseBuilder<T extends BaseBuilder> {
    protected T tryToGetSubType() {
        return (T)this;
    }

    static class SubBuilder extends BaseBuilder {
        void helloFromSubBuilder() {
            System.out.println("this is me");
        }
    }

    public static void main(String[] args) {
        BaseBuilder<SubBuilder> trySub = new SubBuilder();
        trySub.tryToGetSubType().helloFromSubBuilder();
    }
}
```
{: .livecodes }

一切正常，好像没什么问题，那写这么复杂的语法干什么？我们再看看下面这个例子

```java
public class BaseBuilder<T extends BaseBuilder> {
    protected T tryToGetSubType() {
        return (T)this;
    }

    static class BuilderA extends BaseBuilder {
        void helloFromBuilderA() {
            System.out.println("this is A");
        }
    }

    static class MistakenBuilderB extends BaseBuilder<BuilderA> {
        void helloFromBuilderB() {
            System.out.println("this is B");
        }
    }

    public static void main(String[] args) {
        BaseBuilder<BuilderA> builderB = new MistakenBuilderB();
        builderB.tryToGetSubType().helloFromBuilderA();
    }
}
```
{: .livecodes }

```
Exception in thread "main" java.lang.ClassCastException: BaseBuilder$MistakenBuilderB cannot be cast to BaseBuilder$BuilderA
	at BaseBuilder.main(BaseBuilder.java:20)
```