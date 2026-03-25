# synchronized基础与使用

## 1.1 从一个线程安全问题开始

让我们先看一个经典问题：两个线程同时对共享变量执行自增操作。

```java
public class Counter {
    private int count = 0;
    
    public void increment() {
        count++; // 不是原子操作！
    }
    
    public int getCount() {
        return count;
    }
}

// 测试代码
public class Test {
    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();
        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) counter.increment();
        });
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) counter.increment();
        });
        t1.start();
        t2.start();
        t1.join();
        t2.join();
        System.out.println("最终结果: " + counter.getCount()); // 期望20000，实际小于20000
    }
}

```

运行结果：多次执行，结果总是小于20000，有时甚至相差甚远。

问题根源：**count++**看似一行代码，但在JVM中分解为三条指令：

从主内存读取count到工作内存（读）
对count进行加1操作（改）
将结果写回主内存（写）
当两个线程同时执行这三步时，可能发生交替执行，导致最后写入的值覆盖了之前的计算结果——这就是典型的竞态条件。

## 1.2 synchronized是什么？

synchronized是Java提供的一个关键字，译为“同步”。它可以保证在同一时刻，最多只有一个线程执行被它修饰的代码段，从而解决并发环境下的线程安全问题。

从专业角度说，synchronized实现了互斥访问，它保证了三个关键特性：

| 特性       | 说明                                                   |
| ---------- | :----------------------------------------------------- |
| **原子性** | 被保护的代码块要么全部执行，要么完全不执行，不会被打断 |
| **可见性** | 一个线程修改共享变量后，其他线程能立即看到最新值       |
| **有序性** | 禁止编译器和处理器对同步块内的代码进行指令重排序       |

## 1.3 初识synchronized的三种用法

synchronized的使用非常灵活，可以根据需要选择不同的加锁对象。下面我们通过三个典型场景来理解它们的区别。

### 1.3.1 修饰实例方法

```java
public class SyncMethodDemo {
    private int count = 0;
    
    // synchronized修饰实例方法，锁是当前对象this
    public synchronized void increment() {
        count++;
    }
}
```

**特点**：

- 锁对象是调用该方法的**实例对象**（即this）
- 同一个对象的多个synchronized实例方法，共用同一把锁
- 不同对象的方法互不干扰

**示意图**：

```
线程A ──> obj1.increment() ──> 获取obj1锁 ──> 执行
线程B ──> obj1.increment() ──> 等待obj1锁
线程C ──> obj2.increment() ──> 获取obj2锁 ──> 执行（与A不冲突）
```

### 1.3.2 修饰静态方法

```
public class SyncStaticDemo {
    private static int count = 0;
    
    // synchronized修饰静态方法，锁是当前类的Class对象
    public static synchronized void increment() {
        count++;
    }
}

```

特点：

- 锁对象是当前类的Class对象（如SyncStaticDemo.class）
- 所有实例对象共享同一把类锁
- 静态方法锁与实例方法锁互不干扰

思考题：如果一个类既有synchronized静态方法，又有synchronized实例方法，两个线程分别调用它们，会互斥吗？

答案：不会。因为一个是类锁，一个是对象锁，两把不同的锁。

### 1.3.3 修饰代码块

```java
public class SyncBlockDemo {
    private Object lock = new Object();
    private int count = 0;
    
    public void increment() {
        // 同步代码块，锁是指定的lock对象
        synchronized (lock) {
            count++;
        }
    }
    
    public void decrement() {
        // 也可以锁this
        synchronized (this) {
            count--;
        }
    }
}
```

**特点**：

- 锁对象可以**任意指定**，灵活性最高
- 可以精确控制同步范围，提高并发性能
- 常用锁对象：this、自定义锁对象、类.class

## 1.4 深入理解锁的范围

### 1.4.1 三种锁的对比表格

| 使用形式     | 锁对象            | 作用范围   | 典型应用场景 |
| ------------ | ----------------- | ---------- | ------------ |
| 修饰实例方法 | 当前实例对象      | 单个实例内 | 保护实例变量 |
| 修饰静态方法 | 当前类的Class对象 | 所有实例间 | 保护静态变量 |
| 修饰代码块   | 指定的任意对象    | 代码块内   | 细粒度控制   |

### 1.4.2 常见面试题解析

**问题1：synchronized修饰代码块可以给类加锁吗？**
当然可以！只要在括号内传入`类名.class`即可。例如：

```java
synchronized (SyncBlockDemo.class) {
    // 这是类锁
}
```

**问题2：构造方法可以用synchronized修饰吗？**
不可以！Java语法规定构造方法不能是同步的。实际上，构造方法本身就是线程安全的，因为JVM会保证在对象初始化完成前，其他线程无法访问该对象。

**问题3：静态同步方法和非静态同步方法同时调用会互斥吗？**
不会互斥。假设线程A调用实例对象的非静态同步方法，线程B同时调用该对象所属类的静态同步方法，它们持有的是两把不同的锁（对象锁 vs 类锁），因此可以并行执行。

## 1.5 synchronized的核心特性

### 1.5.1 可重入性

**概念**：同一个线程在持有锁的情况下，可以再次获取同一把锁，而不会被阻塞。

```java
public class ReentrantDemo {
    public synchronized void methodA() {
        System.out.println("进入methodA");
        methodB(); // 直接调用，不会死锁
    }
    
    public synchronized void methodB() {
        System.out.println("进入methodB");
    }
}
```

**为什么需要可重入？**
如果没有可重入性，线程在调用methodA获取锁后，调用methodB时发现自己还要申请同一把锁，就会形成死锁。这显然不合理。

**实现原理**：每个锁关联一个持有线程和一个计数器。线程第一次获取锁时，计数器置为1；同一线程再次获取时，计数器递增；释放一次，计数器递减。直到计数器归零，锁才真正释放。

### 1.5.2 可见性保证

synchronized不仅能**保证原子性**，还能保证**内存可见性**。JMM（Java内存模型）规定：

**线程释放锁时，会将工作内存中的共享变量刷新到主内存**
**线程获取锁时，会清空工作内存，从主内存重新读取共享变量**
这就确保了：一个线程修改的共享变量，在释放锁后，其他线程能立即看到最新值。

## 1.6 小结

- synchronized是Java内置的同步关键字，解决原子性、可见性、有序性问题
- 三种使用方式：实例方法（锁this）、静态方法（锁Class对象）、代码块（锁任意对象）
- 核心特性：可重入性、可见性、互斥性
- 不同锁对象决定了不同的同步范围