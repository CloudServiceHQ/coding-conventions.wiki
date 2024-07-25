# 이름 (Naming)
## 식별자에는 영문/숫자/언더스코어만 허용
* 변수명, 클래스명, 메서드명 등에는 영어와 숫자만을 사용한다.
* 상수에는 단어 사이의 구분을 위하여 언더스코어(_)를 사용한다. 
* 정규표현식 `[^A-Za-z0-9_]`에 부합해야 한다.

<br/> 

## 한국어 발음대로의 표기 금지
* 식별자의 이름을 한글 발음을 영어로 옮겨서 표기하지 않는다. 
* 한국어 고유명사는 예외이다.  

_나쁜 예_
```java
moohyungJasan (무형자산)
```  

_좋은 예_
```java
intangibleAssets (무형자산)
```

<br/> 

## 패키지 이름은 소문자로 구성
* 패키지 이름은 소문자를 사용하여 작성한다. 
* 단어별 구문을 위해 언더스코어(`_`)나 대문자를 섞지 않는다.

_나쁜 예_
```java
package com.example.domainUrl  

package com.example.domain_url
```  

_좋은 예_
```java
package com.example.domainurl
```

<br/> 


## 클래스/인터페이스 이름에 대문자 카멜표기법 적용
* 클래스 이름은 단어의 첫 글자를 대문자로 시작하는 대문자 카멜표기법(Upper camel case)을 사용한다. 파스칼표기법(Pascal case)으로도 불린다.  

_나쁜 예_
```java
public class order  

public class Memberreport
```  

_좋은 예_
```java
public class Order  

public class MemberReport
```

<br/> 

## 클래스 이름에 명사 사용
* 클래스 이름은 명사나 명사절로 짓는다.  

_나쁜 예_
```java
public class Move

public class Create
```  

_좋은 예_
```java
public class Animal

public class Dog
```

<br/> 

## 인터페이스 이름에 명사/형용사 사용
* 인터페이스(interface)의 이름은 명사/명사절로 혹은 형용사/형용사절로 짓는다.

_좋은 예_
```java
public interface RowMapper

public interface AutoClosable
```

<br/> 

## 메서드 이름에 소문자 카멜표기법 적용
* 메서드의 이름에는 첫 번째 단어를 소문자로 작성한다.
* 이어지는 단어의 첫 글자를 대문자로 작성하는 소문자 카멜표기법(Lower camel case)를 사용한다.

_나쁜 예_
```java
public void CreatePost(Post post)

public void Removepost(Long postId)
```  

_좋은 예_
```java
public void createPost(Post post)  

public void removePost(Long postId)
```  

<br/> 

## 메서드 이름은 동사/전치사로 시작
* 메서드명은 기본적으로는 동사로 시작한다. 
* 다른 타입으로 전환하는 메서드나 빌더 패턴을 구현한 클래스의 메서드에는 전치사를 쓸 수 있다.   

_나쁜 예_
```java
public void animalMove()  
  
public String nameGet()   

```  

_좋은 예_
```java
public void moveAnimal()  

public String getName()  

// 전환 메서드의 전치사
toString() 

// Builder 패턴 적용한 클래스의 메서드의 전치사
withUserId(String id)
```  

<br/> 

## 상수는 대문자와 언더스코어로 구성
* 상태를 가지지 않는 자료형이면서 `static final`로 선언되어 있는 필드일 때를 상수로 간주한다.
* 상수 이름은 대문자로 작성한다.
* 복합어는 언더스코어(`_`)를 사용하여 단어를 구분한다.

_좋은 예_
```java
public final String SUCCESS_SAVE_MESSAGE = "저장이 성공되었습니다";

public final int UNLIMITED = -1;

public final String POSTAL_CODE_EXPRESSION = "POST";
```  

<br/> 

## 변수에 소문자 카멜표기법 적용
* 상수가 아닌 클래스의 멤버변수/지역변수/메서드 파라미터에는 소문자 카멜표기법(Lower camel case)을 사용한다.

_나쁜 예_
```java
private boolean IsAuthorized;
  
private String AccessToken;
```  

_좋은 예_
```java
private boolean isAuthorized;

private String accessToken;
```  

<br/> 

## Boolean 변수는 is · has로 시작
* bool 변수는 기본적으로는 is · has로 시작한다.

### is 용법
#### 1. is + 명사 
* `(무엇)인가?`라는 뜻으로 쓰인다.  

_좋은 예_
```java
// user는 학생인가?
private boolean isStudent;
```  

<br/>

#### 2. is + 현재진행형 (~ing)
* `~하는 중인가?`라는 뜻으로 쓰인다.  

_좋은 예_
```java
// 실행 중인가?  
private boolean isExecuting; 

// 대기 중인가?
private boolean isPending; 
```  

<br/>

#### 3. is + 형용사
* is + 형용사/수동태절(`~ed`)로 짓는다.

_좋은 예_
```java
private boolean isSelected;  

private boolean isHidden;
```  

<br/>

### has 용법
#### 1. has + 명사
* `~를 가지고 있는가?`라는 뜻으로 쓰인다.  

_좋은 예_
```java
// iCloud 계정을 가지고 있는가?
private boolean hasICloudAccount;

// video를 가지고 있는가?
private boolean hasVideo;
```  

<br />

#### 2. has + 과거분사
* `~가 유지되고 있는가?`라는 뜻으로 쓰인다.  
* 현재 완료형인 경우 `과거에 완료된 것이 현재까지 유지가 되고 있다.`라는 뜻으로 쓰인다.  

_좋은 예_
```java
// 연결되어 있는가?
private boolean hasConnected;

// 끝났는가?
private boolean hasEnded;
```  

<br />

## 임시 변수 외에는 1 글자 이름 사용 금지
* 메서드 블럭 범위 이상의 생명 주기를 가지는 변수에는 1글자로 된 이름을 쓰지 않는다.
* 반복문의 인덱스나 람다 표현식의 파라미터 등 짧은 범위의 임시 변수에는 관례적으로 1글자 변수명을 사용할 수 있다.

_나쁜 예_
```java
Member m = new Member();
```  

_좋은 예_
```java
Member member = new Member();
```  

<br />
