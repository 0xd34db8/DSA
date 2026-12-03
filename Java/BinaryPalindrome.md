```java
import java.util.*;
public class BinaryPalindromeChecker{
public static boolean isBinaryPalindrome(int x){
    int reversed = 0;
    int original = x;

    while(x > 0){
        reversed <<= 1;     // Left shift by 1 bit
        reversed |= (x & 1);
        x >>= 1;
    }

    return reversed == original;
}

```

```java
public static void main(String[] args){
    Scanner sc = new Scanner(System.in);
    int x = sc.nextInt();

    if(isBinaryPalindrome(x))
        sout(x + "...");

    else
        sout(x + "...");
    }
}
```
