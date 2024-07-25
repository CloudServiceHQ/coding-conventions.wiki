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
if (line.startWith(WARNING_PREFIX)) {
    return LogPattern.WARN;
}
else if (line.startWith(DANGER_PREFIX)) {
    return LogPattern.DANGER;
}
else {
    return LogPattern.NORMAL;
}
```  

_좋은 예_
```java
if (line.startWith(WARNING_PREFIX)) {
    return LogPattern.WARN;
} else if (line.startWith(DANGER_PREFIX)) {
    return LogPattern.NORMAL;
} else {
    return LogPattern.NORMAL;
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