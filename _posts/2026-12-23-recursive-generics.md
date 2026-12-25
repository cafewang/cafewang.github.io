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

泛型参数大家应该不陌生，比如 `List<String>` 里的 `String` 就指定了元素类型。那 `BaseBuilder<T extends BaseBuilder<T>>` 里，怎么还没把 `T` 定义完，右边就用上了 `T`？

不妨先代入一个具体的类型。假如想写 `BaseBuilder<SubBuilder>`，编译器就要检查：`SubBuilder` 是不是 `BaseBuilder<SubBuilder>` 的子类型？这就是所谓的递归上界。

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

这里传入的是没带类型参数的 `BaseBuilder`，也就是原始类型（raw type），它不满足这个上界。那换成一个继承了 `BaseBuilder` 的子类就行了吗？

```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    static class OtherBuilder extends BaseBuilder<OtherBuilder> {}
    static class SubBuilder extends BaseBuilder<OtherBuilder> {}

    public static void main(String[] args) {
        BaseBuilder<SubBuilder> trySub;
    }
}
```
{: .livecodes }

这次两个子类的声明都合法，报错的是 `main` 里那行变量声明：
```
error: type argument SubBuilder is not within bounds of type-variable T
```

`SubBuilder` 继承的是 `BaseBuilder<OtherBuilder>`，并不是我们需要的 `BaseBuilder<SubBuilder>`。把它传给父类的类型参数换成自己，再试一次：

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

这里打印出了 `this is me`。有意思的是，变量 `trySub` 的声明类型是 `BaseBuilder<SubBuilder>`，它本身没有 `helloFromSubBuilder()` 方法，为什么接着调用就可以了？

因为 `tryToGetSubType()` 的返回类型是 `T`，代入后就是 `SubBuilder`。返回的还是原来那个对象，变化的是编译器看待它的类型。不过，`(T) this` 会产生未经检查的强转警告。这个警告要紧吗？

## 递归上界能保证什么？

先把上界放宽成 `T extends BaseBuilder`，其他地方不变：

```java
public class BaseBuilder<T extends BaseBuilder> {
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

还是能打印出 `this is me`。可见只要方法返回 `T`，这个例子就能链起来。那换回更严格的递归上界，能保证 `(T) this` 一定安全吗？

```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    protected T tryToGetSubType() {
        return (T)this;
    }

    static class BuilderA extends BaseBuilder<BuilderA> {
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

这段代码能编译，运行时却会抛出 `ClassCastException`。`MistakenBuilderB` 传给父类的 `T` 是 `BuilderA`，而 `BuilderA` 确实继承了 `BaseBuilder<BuilderA>`，所以编译器检查通过了。它并没有要求 `MistakenBuilderB` 自己也是 `BuilderA`。

由于类型擦除，方法里的 `(T) this` 并不会检查 `this` 是不是 `BuilderA`。直到调用方要在返回值上调用 `helloFromBuilderA()`，才会按 `BuilderA` 做类型检查。这时拿到的却是 `MistakenBuilderB` 对象：
```
Exception in thread "main" java.lang.ClassCastException: BaseBuilder$MistakenBuilderB cannot be cast to BaseBuilder$BuilderA
```

## 再继承一层呢？

如果 `SubBuilder` 已经继承了 `BaseBuilder<SubBuilder>`，那么它的子类 `SubSubBuilder` 会自动把 `T` 换成自己吗？先看一种看起来能做到这一点的写法。注意，这次 `SubBuilder` 继承的是原始类型 `BaseBuilder`。

```java
public class BaseBuilder<T extends BaseBuilder> {
    protected T tryToGetSubType() {
        return (T)this;
    }

    static class SubBuilder extends BaseBuilder {
        void helloFromSubBuilder() {
            System.out.println("this is SubBuilder");
        }
    }

    static class SubSubBuilder extends SubBuilder {
        void helloFromSubSubBuilder() {
            System.out.println("this is SubSubBuilder");
        }
    }

    public static void main(String[] args) {
        BaseBuilder<SubBuilder> subBuilder = new SubSubBuilder();
        subBuilder.tryToGetSubType().helloFromSubBuilder();
        BaseBuilder<SubSubBuilder> subsubBuilder = (SubSubBuilder)subBuilder;
        subsubBuilder.tryToGetSubType().helloFromSubSubBuilder();
    }
}
```
{: .livecodes }

两行都能打印出来，但这里有个容易忽略的细节：`(SubSubBuilder) subBuilder` 只检查了对象是不是 `SubSubBuilder`。把它赋给 `BaseBuilder<SubSubBuilder>`，和前面赋给 `BaseBuilder<SubBuilder>` 一样，都依赖于原始类型带来的未经检查的转换。这次能运行，是因为一开始创建的恰好就是 `SubSubBuilder`。

不妨把 `SubBuilder` 的父类改回 `BaseBuilder<SubBuilder>` 再试试。此时 `T` 已经固定为 `SubBuilder`，再继承一层也不会改变它。`SubSubBuilder` 虽然是 `SubBuilder` 的子类，但 `BaseBuilder<SubSubBuilder>` 和 `BaseBuilder<SubBuilder>` 之间没有这种继承关系，第二次赋值就通不过编译了。

## 用在链式调用里

回到最初的需求：父类负责设置 `id` 和 `name`，子类负责设置 `age`，我们希望这几个方法可以穿插调用。这里沿用前面的 `BaseBuilder`，把 `(T) this` 这一步集中到 `self()` 里，父类的各个 setter 就不用重复写强转了：

```java
public class BaseBuilder<T extends BaseBuilder<T>> {
    protected Integer id;
    protected String name;

    protected T self() {
        return (T) this;
    }

    public T setId(int id) {
        this.id = id;
        return self();
    }

    public T setName(String name) {
        this.name = name;
        return self();
    }

    static class SubBuilder extends BaseBuilder<SubBuilder> {
        private Integer age;

        public SubBuilder setAge(int age) {
            this.age = age;
            return this;
        }

        void print() {
            System.out.printf("id:%d name:%s age:%d%n", id, name, age);
        }
    }

    public static void main(String[] args) {
        new SubBuilder()
            .setId(1)
            .setAge(10)
            .setName("Gromit")
            .print();
    }
}
```
{: .livecodes }

运行结果是 `id:1 name:Gromit age:10`。这里最值得看的是 `setId(1).setAge(10)`：`setId` 定义在父类里，但在 `SubBuilder` 上调用时，返回类型是 `SubBuilder`，所以紧接着就能调用子类独有的 `setAge`。

不妨把 `new SubBuilder()` 换成 `new BaseBuilder<SubBuilder>()` 再跑一次。代码仍然能编译，但调用 `setAge(10)` 前就会抛出 `ClassCastException`。虽然我们把 `SubBuilder` 传给了 `T`，实际创建的却是一个 `BaseBuilder` 对象。

## 结语

回头再读 `BaseBuilder<T extends BaseBuilder<T>>`，可以把它拆成两个问题：方法返回 `T`，决定了调用方接下来能调哪些方法；`T extends BaseBuilder<T>`，则保证了在 `T` 上调用父类那些返回 `T` 的方法，拿到的仍然是 `T`。这就是签名里第二次出现 `T` 的用处。

递归上界约束的是类型参数，不能保证当前对象就是 `T`。这也是为什么 `self()` 里的 `(T) this` 仍然会产生未经检查的强转警告。实际开发中，可以把 `BaseBuilder` 改成抽象类，声明 `protected abstract T self();`，让具体子类实现 `return this;`。这样，子类返回的 `this` 能不能赋给 `T`，编译器就能帮我们检查了。

写一个没有继承需求的 Builder，直接 `return this` 就够了。等到多个子类要复用父类的链式方法，又不想每个子类都重写一遍 `setId`、`setName` 时，再考虑递归泛型也不迟。