**Important Note:** The library the documentation has moved to [www.mockneat.com](www.mockneat.com). The information found on this wiki is quite outdated. Please check the new site.

***

`MockNeat` is the main class of the library and the source of *all evil*.

To obtain a `MockNeat` instance:

*  Re-use the default instance of a ```MockNeat``` class that internally uses a [ThreadLocalRandom](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ThreadLocalRandom.html) implementation from the Java library.

```java
MockNeat mock = MockNeat.threadLocal();
```

* Re-use the default instance of a ```MockNeat``` class that internally uses a [SecureRandom](http://docs.oracle.com/javase/8/docs/api/java/security/SecureRandom.html) implementation from the Java library.

```java
MockNeat mock = MockNeat.secure();
```

* Re-use the default instance of a ```MockNeat``` class that internally uses the *old* [Random](https://docs.oracle.com/javase/8/docs/api/java/util/Random.html) class from the Java library. 

```java
MockNeat mock = MockNeat.old();
```

* Call the constructor:

```java
Long seed = 123l;
MockNeat mock = new MockNeat(RandomType.SECURE, seed);
```

`RandomType.SECURE` is the only type that supports seeding. 

If you try to create a `MockNeat` object of other type (eg.: `RandomType.THREAD_LOCAL`) an exception will be thrown:

```java
Exception in thread "main" java.lang.UnsupportedOperationException
	at java.base/java.util.concurrent.ThreadLocalRandom.setSeed(ThreadLocalRandom.java:191)
	at net.andreinc.mockneat.MockNeat.<init>(MockNeat.java:151)
	at net.andreinc.mockneat.examples.Secure.main(Secure.java:8)
```