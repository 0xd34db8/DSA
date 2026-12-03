```java
import java.util.*;
public class ClassName{
public static int swapNibbles(int x){
    return ((n & 0x0F) << 4 | (n & 0xF0) >> 4);
}

```

```java
public static void main(String[] args){
    Scanner sc = new Scanner(System.in);
    int x = sc.nextInt();

    swapNibbles(int x);
    }
}
```
