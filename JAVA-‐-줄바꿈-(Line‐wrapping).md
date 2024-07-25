# 줄바꿈 (Line-wrapping)
* 줄바꿈은 작성한 명령어가 줄 너비를 초과했을 경우 코드 가독성을 위해서 강제로 줄을 바꾸는 것을 말한다.

<br/>

## `package`, `import` 선언문은 한 줄로
* `package`, `import` 선언문 중간에서는 줄을 바꾸지 않는다. 
* 최대 줄수를 초과하더라도 한 줄로 쓴다.

<br/>

## 줄바꿈 후 추가 들여쓰기
* 줄바꿈 이후 이어지는 줄에서는 최초 시작한 줄에서보다 적어도 1단계의 들여쓰기를 더 추가한다. 

_좋은 예_
```java
AbstractAggregateRootTest.AggregateRoot proxyAggregateRoot =
        em.getReference(AbstractAggregateRootTest.AggregateRoot.class, aggregateRoot.getId());
```

<br/>

## 줄바꿈 허용 위치
* 가독성을 위해 줄을 바꾸는 위치는 다음 중의 하나로 한다.
  * `extends` 선언 후
  * `implements` 선언 후
  * `throws` 선언 후
  * 시작 소괄호(`(`) 선언 후
  * 콤마(`,`) 후
  * `.` 전
  * 연산자 전
     * `+`, `-`, `*`, `/`, `%`
     * `==`, `!=`, `>=`, `>`, `⇐`, `<`, `&&`, `||`
     * `&`, `|`, `^`, `>>>`, `>>`, `<<`, `?`
* `instanceof` 전 

_좋은 예_
```java
public boolen isAbnormalAccess (
    User user, AccessLog log) {

    String message = user.getId() + "|" | log.getPrefix()
        + "|" + SUFFIX;
}
```