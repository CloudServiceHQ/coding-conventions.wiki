# 중괄호 (Braces)
* 중괄호(`{`,`}`) 는 클래스, 메서드, 제어문의 블럭을 구분한다.

<br/>

## K&R 스타일로 중괄호 선언
* 클래스 선언, 메서드 선언, 조건/반복문 등의 코드 블럭을 감싸는 중괄호에 적용되는 규칙이다.
* 중괄호 선언은 K&R 스타일(Kernighan and Ritchie style)을 따른다.
* 줄의 마지막에서 시작 중괄호`{`를 쓰고 열고 새줄을 삽입한다. 
* 블럭을 마친후에는 새줄 삽입 후 중괄호`}`를 닫는다. 

_나쁜 예_
```java
public class MemberSearchConditionParser
{
    public boolean isValidName(String name)
    {
        if (name == null)
        {
            return false;
        }

        for (char ch : name.toCharArray())
        {
             ....
        }
        return true;
    }
}
```  

_좋은 예_
```java
public class MemberSearchConditionParser {
    public boolean isValidName(String name){
        if (name == null){
            return false;
        }

        for (char ch : name.toCharArray()){
             ....
        }

        return true;
    }
}
```

<br/>

## 닫는 중괄호와 같은 줄에 `else`, `catch`, `finally`, `while` 선언
* 아래의 키워드는 닫는 중괄호(`}`) 와 같은 줄에 쓴다.
  * else
  * catch, finaly
  * do-while 문에서의 while 

_나쁜 예_
```java
if (name.equals(USERNAME)) {
    return new Member(name, ROLE_UER);
}
else if (name.equals(ADMIN) {
    return new Member(name, ROLE_ADMIN);
}
else {
    return null;
}
```  

_좋은 예_
```java
if (name.equals(USERNAME)) {
    return new Member(name, ROLE_UER);
} else if (name.equals(ADMIN) {
    return new Member(name, ROLE_ADMIN);
} else {
    return null;
}
```

_나쁜 예_
```java
try {
    writeLog();
}
catch (IOException ioe) {
    reportFailure(ioe);
}
finally {
    writeFooter();
}
```  

_좋은 예_
```java
try {
    writeLog();
} catch (IOException ioe) {
    reportFailure(ioe);
} finally {
    writeFooter();
}
```

_나쁜 예_
```java
do {
    write(line);
    line = readLine();
}
while (line != null);
```  

_좋은 예_
```java
do {
    write(line);
    line = readLine();
} while (line != null);
```

<br/>

## 빈 블럭에 새줄 없이 중괄호 닫기 허용
* 내용이 없는 블럭을 선언할 때는 같은 줄에서 중괄호를 닫는 것을 허용한다.

_좋은 예_
```java
public void move() {}
```

<br/>

## 조건/반복문에 중괄호 필수 사용
* 조건, 반복문이 한 줄로 끝더라도 중괄호를 활용한다. 
* 이 문서에 언급된 중괄호의 전후의 공백, 제어문 앞 뒤의 새줄 규칙도 함께 고려한다.


_나쁜 예_
```java
if (name == null) return false;

for (String name : names) if (name == null) return false;
```  

_좋은 예_
```java
if (name == null) {
	return false;
}

for (String name : names) {
 	if (name == null) {
    	return false;
     }
}
```