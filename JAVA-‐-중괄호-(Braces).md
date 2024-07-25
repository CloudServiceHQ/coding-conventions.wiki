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