# Java 기본 입출력 & 사칙연산 코드 요소 상세 정리


### 1. public static void main(String[] args)
```
Java 프로그램의 시작 메서드이다.
JVM(Java Virtual Machine)은 프로그램 실행 시 반드시 이 메서드를 찾아 호출한다.

- public  
  JVM은 외부에서 이 메서드에 접근해야 하므로 public이어야 한다.

- static  
  프로그램 시작 시에는 아직 객체가 생성되지 않았기 때문에,
  객체 생성 없이 바로 호출할 수 있도록 static으로 선언한다.

- void  
  main 메서드의 실행 결과는 JVM에서 사용하지 않으므로 반환값이 없다.

- main  
  JVM이 유일하게 인식하는 프로그램 시작 메서드의 이름이다.

- String[] args  
  프로그램 실행 시 전달되는 문자열 인자를 저장하는 배열이다.
  코딩테스트에서는 거의 사용하지 않지만 문법상 필수 요소이다.

이 형태는 변경할 수 없다.
```

### 2. throws Exception
```
- readLine()과 같은 입출력 메서드는 실행 중 오류가 발생할 수 있기 때문에 -자바 문법상 반드시 예외 처리가 필요하다.

- throws Exception은 발생 가능한 예외 처리를 JVM에게 위임하는 방식이다.  try-catch를 작성하지 않고코드를 간결하게 유지하기 위해 주로 사용한다.

```

### 3. System.in
```
- 키보드로 입력된 데이터를 자바 프로그램으로 전달하는 표준 입력 스트림이다.
- 자바는 키보드 입력을 직접 처리하지 않고 System.in을 통해서만 입력을 받는다.

- System.in으로 전달되는 데이터는 문자(String)가 아니라 byte(바이트) 형태이다.

```

### 4. InputStreamReader
```
- byte 단위로 들어오는 입력 데이터를 문자(char) 단위로 변환하는 역할을 한다.

- System.in으로 받은 입력은 그대로는 문자열 처리나 숫자 변환이 불가능하므로, 문자 스트림으로 변환하는 과정이 반드시 필요하다.

```

### 5. BufferedReader
```
- 문자 스트림을 버퍼에 저장한 뒤 한 번에 읽어 입력 속도를 크게 향상시키는 역할을 한다.

- 한 글자씩 처리하는 방식보다 효율적이며, Scanner보다 성능이 좋아 코딩테스트에서 표준 입력 방식으로 사용된다.

```

### 6. readLine()
```
- BufferedReader에서 제공하는 메서드로, 엔터(Enter)를 기준으로 한 줄 전체를 문자열로 읽는다.

예를 들어 다음과 같은 입력이 주어지면

3 2

readLine()의 결과는 다음과 같다.

"3 2"

이 시점에서는 숫자가 아닌 문자열 상태이다.
```

### 7. StringTokenizer
```
- 하나의 문자열을 공백 또는 지정한 구분자를 기준으로 여러 개의 문자열로 분리하는 클래스이다.

- 한 줄에 여러 값이 입력되는 문제에서 각 값을 개별적으로 처리하기 위해 사용한다.

 예:
"3 2" -> "3", "2"
```

### 8. nextToken()
```
- StringTokenizer에 의해 분리된 문자열을 순서대로 하나씩 반환하는 메서드이다.

- 반환 타입은 String이며, 숫자 연산을 수행하려면 반드시 변환 과정이 필요하다.

```

### 9. Integer.parseInt()
```
- 문자열(String)을 정수(int)로 변환하는 메서드이다.

- StringTokenizer로 얻은 값은 문자열이므로 덧셈, 뺄셈, 곱셈, 나눗셈과 같은 연산을 수행하기 위해 숫자 타입으로 변환해야 한다.

예:
"3" -> 3
```

### 10. double 변환 (A / B 문제)
```
정수형 변수끼리 나눗셈을 수행하면
결과도 정수형으로 계산되어 소수점이 버려진다.

실수 결과가 필요한 문제에서는
피연산자 중 하나를 double로 변환하여
실수 나눗셈이 이루어지도록 해야 한다.

예:
(double) A / B
```



### 11. 산술 연산자
```
- + : 덧셈
- - : 뺄셈
- * : 곱셈
- / : 나눗셈

A/B 문제의 경우 실수형 연산이 필요하다.
```


### 12. System.out.println()
```
계산된 결과를 콘솔에 출력하는 표준 출력 메서드이다.
출력 후 자동으로 줄바꿈이 이루어진다.

System.in이 입력을 담당한다면,
System.out은 출력 역할을 담당한다.

```

### 13. 전체 입력 -> 처리 -> 출력 흐름
```
키보드 입력
→ System.in
→ InputStreamReader
→ BufferedReader
→ readLine()
→ StringTokenizer
→ nextToken()
→ parseInt / double 변환
→ 산술 연산
→ System.out.println()
```

## 기본 사칙연산 문제 공통 코드 예시

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());

        int A = Integer.parseInt(st.nextToken());
        int B = Integer.parseInt(st.nextToken());

        System.out.println(A + B); // +, -, *, / 로 변경 가능
    }
}