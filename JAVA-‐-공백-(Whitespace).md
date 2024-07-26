# 공백 (Whitespace)
* 빈줄을 포함하여 모든 줄은 탭이나 공백으로 끝내지 않는다.

<br/>

## 대괄호 뒤에 공백 삽입
* 닫는 대괄호(`]`) 뒤에 `;`으로 문장이 끝나지 않고 다른 선언이 올 경우 공백을 삽입한다.

_나쁜 예_
```java
int[]masks = new int[]{0, 1, 1};
```  

_좋은 예_
```java
int[] masks = new int[] {0, 1, 1};
```

<br/>

## 중괄호의 시작 전, 종료 후에 공백 삽입
* 여는 중괄호(`{`) 앞에는 공백을 삽입한다. 
* 닫는 중괄호(`}`) 뒤에 `else`, `catch` 등의 키워드가 있을 경우 중괄호와 키워드 사이에 공백을 삽입한다.

_좋은 예_
```java
public void printWarnMessage(String line) {
    if (line.startsWith(WARN_PREFIX)) {
        ...
    } else {
        ...
    }
}
```

<br/>

## 제어문 키워드와 여는 소괄호 사이에 공백 삽입
* `if`, `for`, `while`, `catch`, `synchronized`, `switch`와 같은 제어문 키워드의 뒤에 소괄호(`(`,`)`)를 선언하는 경우, 시작 소괄호 앞에 공백을 삽입한다.

_좋은 예_
```java
if (maxLine > LIMITED) {
    return false;
}
```

<br/>

## 식별자와 여는 소괄호 사이에 공백 미삽입
* 식별자와 여는 소괄호(`(`) 사이에는 공백을 삽입하지 않는다. 
* 생성자와 메서드의 선언, 호출, 애너테이션 선언 뒤에 쓰이는 소괄호가 그에 해당한다.

_나쁜 예_
```java
public StringProcessor () {} // 생성자

@Cached ("local")
public String removeEndingDot (String original) {
    assertNotNull (original);
    ...
}
```  

_좋은 예_
```java
public StringProcessor() {} // 생성자

@Cached("local")
public String removeEndingDot(String original) {
    assertNotNull(original);
    ...
}
```

<br/>

## 타입 캐스팅에 쓰이는 소괄호 내부 공백 미삽입
* 타입캐스팅을 위해 선언한 소괄호의 내부에는 공백을 삽입하지 않는다. 

_나쁜 예_
```java
String message = ( String ) rawLine;
```  

_좋은 예_
```java
String message = (String)rawLine;
```

<br/>

## 제네릭스 산괄호의 공백 규칙
* 제네릭스(Generics) 선언에 쓰이는 산괄호(`<`, `>`) 주위의 공백은 다음과 같이 처리한다.
  * 제네릭스 메서드 선언 일 때만 `<` 앞에 공백을 삽입한다.
  * `<` 뒤에 공백을 삽입하지 않는다.
  * `>` 앞에 공백을 삽입하지 않는다.
  * 아래의 경우를 제외하고는 `>`뒤에 공백을 삽입한다.  
     * 메서드 레퍼런스가 바로 이어질 때
     * 여는 소괄호(`(`)가 바로 이어질 때
     * 메서드 이름이 바로 이어질 때

_좋은 예_
```java
public static <A extends Annotation> A find(AnnotatedElement elem, Class<A> type) { // 제네릭스 메서드 선언
    List<Integer> l1 = new ArrayList<>(); // '(' 가 바로 이어질때
    List<String> l2 = ImmutableList.Builder<String>::new; // 메서드 레퍼런스가 바로 이어질 때
    int diff = Util.<Integer, String>compare(l1, l2); // 메서드 이름이 바로 이어질 때
}
```

<br/>

## 콤마/구분자 세미콜론의 뒤에만 공백 삽입
* 콤마(`,`)와 반복문(`while`, `for`)의 구분자로 쓰이는 세미콜론(`;`)에는 뒤에만 공백을 삽입한다.

_나쁜 예_
```java
for (int i = 0;i < length;i++) {
    display(level,message,i)
}
```  

_좋은 예_
```java
for (int i = 0; i < length; i++) {
    display(level, message, i)
}
```

<br/>

## 콜론의 앞 뒤에 공백 삽입
* 반복문과 삼항연산자에서 콜론(`:`)의 앞 뒤에는 공백을 삽입한다. 
* 라벨 선언 뒤에는 아무런 문자열이 없으므로 앞에만 공백을 삽입한다.

_좋은 예_
```java
for (Customer customer : visitedCustomers) {
    AccessPattern pattern = isAbnormal(accessLog) ? AccessPattern.ABUSE : AccessPattern.NORMAL;
    int grade = evaluate(customer, pattern);

    switch (grade) {
        case GOLD :
            sendSms(customer);
        case SILVER :
            sendEmail(customer);
        default :
            inreasePoint(customer)
    }
}
```

<br/>

## 이항/삼항 연산자의 앞 뒤에 공백 삽입
* 이항/삼항 연산자의 앞 뒤에는 공백을 삽입한다.

_좋은 예_
```java
if (pattern == Access.ABNORMAL) {
    return 0;
}

finalScore += weight * rawScore - absentCount;

if (finalScore > MAX_LIMIT) {
    return MAX_LIMIT;
}
```

<br/>

## 단항 연산자와 연산 대상 사이에 공백을 미삽입
* 단항 연산자와 연산 대상의 사이에는 공백을 삽입하지 않는다.
  * 전위 연산자 : 연산자 뒤에 공백을 삽입하지 않는다.
     * 전위 증감/감소 연산자 : `++`, `--`
     * 부호로 쓰이는 `+`, `-`
     * NOT 연산자 : `~`, `!`
  * 후위 연산자 : 연산자 앞에 공백을 삽입하지 않는다.
     * 후위 증감/감소 연산자 : `++`, `--`

_나쁜 예_
```java
int point = score[++ index] * rank -- * - 1;
```  

_좋은 예_
```java
int point = score[++index] * rank-- * -1;
```

<br/>

## 주석문 기호 전후의 공백 삽입
* 주석의 전후에는 아래와 같이 공백을 삽입한다.
  * 명령문과 같은 줄에 주석을 붙일 때 `//` 앞
  * 주석 시작 기호 `//` 뒤
  * 주석 시작 기호 `/*` 뒤
  * 블록 주석을 한 줄로 작성시 종료 기호 `*/` 앞

_좋은 예_
```java
/*
 * 공백 후 주석내용 시작
 */

System.out.print(true); // 주석 기호 앞 뒤로 공백

/* 주석내용 앞에 공백, 뒤에도 공백 */
```