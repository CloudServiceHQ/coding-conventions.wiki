# 선언 (Declarations)
* 클래스, 필드, 메서드, 변수값, import문 등의 소스 구성요소를 선언할 때 고려해야할 규칙이다.

<br/>

## 소스파일당 1개의 탑레벨 클래스를 담기
* 탑레벨 클래스(Top level class)는 소스 파일에 1개만 존재해야 한다. 
* 여러 개의 클래스로 선언해야 한다면 내부 클래스로 선언한다.
* 내부 클래스 선언 시 `static`으로 선언한다. 

_나쁜 예_
```java
public class ProductDto {
}

class RequestDto{
}

class ResponseDto{
}
```  

_좋은 예_
```java
public class ProductDto {
   public static class RequestDto{
   }

   public static class ResponseDto{
   }
}
```


<br/>

## static import에만 와일드 카드 허용
* 클래스를 import할때는 와일드카드(`*`) 없이 모든 클래스명을 다 쓴다.
* `static import`에서는 와일드카드를 허용한다.

_나쁜 예_
```java
import java.util.*;
```  

_좋은 예_
```java
import java.util.List;
import java.util.ArrayList;
```

<br/>

## 애너테이션 선언 후 새줄 사용
* 클래스, 인터페이스, 메서드, 생성자에 붙는 애너테이션은 선언 후 새줄을 사용한다. 
* 이 위치에서도 파라미터가 없는 애너테이션 1개는 같은 줄에 선언할 수 있다.

_좋은 예_
```java
@RequestMapping("/guests")
public void findGuests() {}

@Override public void destroy() {}
```

<br/>

## 한 줄에 한 문장
* 문장이 끝나는 `;` 뒤에는 새줄을 삽입한다. 
* 한 줄에 여러 문장을 쓰지 않는다.

_나쁜 예_
```java
public int height = 180; int weight = 72;

public int height = 180, weight = 72;
```  

_좋은 예_
```java
public int height = 180;

public int weight = 72;
```

<br/>

## 하나의 선언문에는 하나의 변수만
* 변수 선언문은 한 문장에서 하나의 변수만을 다룬다.

_나쁜 예_
```java
public int height, weight;
```  

_좋은 예_
```java
public int height;
public int weight;
```

<br/>

## 배열에서 대괄호는 타입 뒤에 선언
* 배열 선언에 오는 대괄호(`[]`)는 타입의 바로 뒤에 붙인다. 
* 변수명 뒤에 붙이지 않는다.

_나쁜 예_
```java
public String names[];
```  

_좋은 예_
```java
public String[] names;
```

<br/>

## `long`형 값의 마지막에 `L`붙이기
* long형의 숫자에는 마지막에 대문자 `L`을 붙인다.
* 소문자 `l`보다 숫자 `1`과의 차이가 커서 가독성이 높아진다.

_나쁜 예_
```java
public long base = 54423234211l;
```  

_좋은 예_
```java
public long base = 54423234211L;
```

<br/>
