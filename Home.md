#  사용자에게 숫자 값을 입력 받는 법


* import는 class 밖에 입력해준다.
 ```
import java.util.Scanner;

System.out.println("몇 단 ? : ");
Scanner scanner = new Scanner(System.in);
int number = scanner.nextInt();
```