# 자바의 신

[요약본](http://ebook.pldworld.com/_eBook/%EC%9E%90%EB%B0%94%EC%9D%98%20%E7%A5%9E%20%ED%8A%B9%EB%B3%84%20%EC%9A%94%EC%95%BD%EB%B3%B8/%EC%9E%90%EB%B0%94%ED%8A%B9%EB%B3%84%EC%9A%94%EC%95%BD%EB%B3%B8.v.2013.04.03.pdf)

질문 리스트

- 42쪽에서 Collection 에 선언된 add(), remove(), element() 메소드를 사용하는 것은 권장하지 않는다 라고 했는데 왜???

## JAVA 8 feature

- [forEach() method in Iterable interface](#for-each)
- default and static methods in Interfaces
- Functional Interfaces and Lambda Expressions
- Java Stream API for Bulk Data Operations on Collections
- Java Time API
- Collection API improvements
- Concurrency API improvements
- Java IO improvements
- Miscellaneous Core API improvements


[테스트로 감](#테스트)






### <a id="for-each"></a>forEach() method in Iterable interface (enhanced for loop)

##### 전통적으로

Collection 을 순회할 때 Iterator 를 사용했다. 

##### 자바8부터는

로직에 집중할 수 있게  **java.lang.Iterable** interface 의 메소드인 **forEach** 가 추가되었다.

##### 그러나

적절치 못한 방법으로 사용할 때는 **ConcurrentModificationException** 이 발생할 수 있다.([관련 블로그](https://m.blog.naver.com/PostView.nhn?blogId=tmondev&logNo=220393974518&proxyReferer=https%3A%2F%2Fwww.google.com%2F))

##### 따라서

조작을 해야하는데 불변 컬렉션을 이용해야 할 때에는 **Iterable 을 직접 사용**하거나 **stream API** 를 활용해보자.

```java
List<String> targetList = new ArrayList<String>();
        targetList.add("a");
        targetList.add("b");
        targetList.add("c");
        targetList.add("d");
 
        List<String> lamda = targetList.stream().filter(str->{
            if (StringUtils.equals(str, "a")) {
                return false;
            } 
            return true;
        }).collect(Collectors.toList());
```

# 테스트




