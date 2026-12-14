
# Recursive function
## Objectives

- Students are able to understand the concept of recursive functions
- Students are able to implement recursive functions in program code.
## Practical work 

### Experiment 1

```java
public class exp1 {

    static int faktorialRecursive(int n){

        if (n==0) {

            return (1);

        } else {

            return ( n * faktorialRecursive(n - 1));

        }

    }

    static int faktorialiterative(int n){

        int factor = 1;

        for (int i = n; i >= 1;i--){

            factor = factor * i;

        }

        return factor;

    }

  

    public static void main(String[] args) {

        System.out.println(faktorialRecursive(5));

        System.out.println(faktorialiterative(5))

        ;

    }

}
```
#### Question


1. What is a recursive function? Point out the Base Case and the Recursion Call in the `factorialRecursive()` function, and explain the purpose of each.
2. Run the program with n = 0, 1, and 5. Compare the results of `factorialRecursive()` and `factorialIterative()`. Explain the difference in the execution flow of the two functions.
3. Without running the program, write out the trace of the expansion phase and the substitution phase for the call `factorialRecursive(4)`. Then run the program to check your result.
4. Change the Recursion Call from `factorialRecursive(n-1)` to `factorialRecursive(n+1)`, then run the program with n = 5. Explain why a `StackOverflowError` occurs, and fix the program code.


#### Answer


1. A recursive function is a function that calls itself to solve a smaller version of the same problem.
   - Base case: `if (n == 0) { return (1); }`. It stops the recursion so the calls do not continue forever.
   - Recursion call: `return (n * faktorialRecursive(n - 1));`. It reduces `n` by 1 on each call, moving toward the base case.
2. Results (traced from the code):

| n   | Recursive | iterative |
| --- | --------- | --------- |
| 0   | 1         | 1         |
| 1   | 1         | 1         |
| 5   | 120       | 120       |

   The results are identical.
   - Recursive: the function calls itself repeatedly until `n == 0`, then returns the multiplication results back up the call stack.
   - Iterative: one function call, and a `for` loop updates the `factor` variable directly with no extra calls.
3. Expansion phase:

   ```text
   4 * faktorialRecursive(3)
   3 * faktorialRecursive(2)
   2 * faktorialRecursive(1)
   1 * faktorialRecursive(0)
   return 1 (base case)
   ```

   Substitution phase:

   ```text
   return 1 * 1 = 1
   return 2 * 1 = 2
   return 3 * 2 = 6
   return 4 * 6 = 24
   ```

   Result: `faktorialRecursive(4)` = 24.
4. With `n + 1`, the value of `n` grows (5, 6, 7, ...) and never reaches 0, so the base case is never executed. Each call adds a new frame to the call stack, and the stack runs out of memory, causing `StackOverflowError`. The fix is to change the call back to `n - 1`.

final code:

```java
static int faktorialRecursive(int n){
    if (n==0) {
        return (1);
    } else {
        return ( n * faktorialRecursive(n - 1));
    }
}
````
### Experiment 2


```java
import java.util.Scanner;

public interface exp2 {

    static int calcPower(int x, int y){

        if (y == 0) {

            return (1);

        } else {

            return (x * calcPower(x, y - 1));

        }

    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int number, exponent;

  

        System.out.println("num to calc: ");

        number = sc.nextInt();

        System.out.println("exponent: ");

        exponent = sc.nextInt();

  

        System.out.println(calcPower(number, exponent));

  

    }

}
```

#### Question


1. In Experiment2, explain when the recursive calls of the `calcPower()` function stop. Point out the Base Case and the Recursion Call in this function.
2. Predict the results of the calls `calcPower(5,0)` and `calcPower(0,5)`, then run the program to check your answers. Explain the results.
3. Add program code to print the power calculation series. Example: `calcPower(2,5)` prints 2x2x2x2x2x1 = 32.
4. Create a function `calcPowerIterative()` for comparison. Test both functions using the same input and compare the results.


#### Answer



1. The calls stop when `y == 0`.
   - Base case: `if (y == 0) { return (1); }`.
   - Recursion call: `return (x * calcPower(x, y - 1));`. It reduces `y` by 1 on each call until it reaches 0.
2. `calcPower(5,0)` = 1, because `y == 0` returns 1 immediately (any number to the power 0 is 1). `calcPower(0,5)` = 0, because 0 * 0 * 0 * 0 * 0 * 1 = 0. Running the program gave the same results.
3. Added `printSeries()`. For `calcPower(2,5)` it prints `2x2x2x2x2x1 = 32` (see final code).
4. Added `calcPowerIterative()` (see final code). Both functions give the same results:

| x   | y   | Recursive | Iterative |
| --- | --- | --------- | --------- |
| 2   | 5   | 32        | 32        |
| 5   | 0   | 1         | 1         |
| 0   | 5   | 0         | 0         |

   The recursive version calls itself repeatedly. The iterative version uses one call and a loop.

final code:

```java
import java.util.Scanner;

public class exp2 {
    static int calcPower(int x, int y){
        if (y == 0) {
            return (1);
        } else {
            return (x * calcPower(x, y - 1));
        }
    }

    static void printSeries(int x, int y){
        for (int i = 0; i < y; i++){
            System.out.print(x + "x");
        }
        System.out.println("1 = " + calcPower(x, y));
    }

    static int calcPowerIterative(int x, int y){
        int result = 1;
        for (int i = 1; i <= y; i++){
            result = result * x;
        }
        return result;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number, exponent;

        System.out.println("num to calc: ");
        number = sc.nextInt();
        System.out.println("exponent: ");
        exponent = sc.nextInt();

        System.out.println("recursive: " + calcPower(number, exponent));
        printSeries(number, exponent);
        System.out.println("iterative: " + calcPowerIterative(number, exponent));
    }
}
```


### Experiment 3

```java
import java.util.Scanner;

  

public class exp3 {

    static double calcProfit(double balance, int years){

        if (years == 0) {

            return  (balance);

        } else {

            return (1.11 * calcProfit(balance, years -1));

        }

    }

  

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double initBal;

        int years;

  

        System.out.println("init balance ampount: ");

        initBal = sc.nextDouble();

        System.out.println("invest duration(years): ");

        years = sc.nextInt();

  

        System.out.println("bal after " + years + " years: ");

        System.out.println(calcProfit(initBal, years));

    }

}
```

#### Question


1. In Experiment3, point out the Base Case and the Recursion Call in the `calcProfit()` function, and explain the purpose of each.
2. Write out the trace of the expansion phase and the substitution phase for the call `calcProfit(100000,3)`, then run the program to check the result.
3. Predict the results of the calls `calcProfit(100000,0)` and `calcProfit(100000,1)`, then verify them by running the program.
4. Modify the `calcProfit()` function so that the profit percentage becomes an additional parameter. Test the program with an initial balance of Rp100,000, profit percentages of 5% and 10%, and an investment duration of 3 years. Compare the results.


#### Answer


1. - Base case: `if (years == 0) { return (balance); }`. It stops the recursion when there are no years left and returns the balance as it is.
   - Recursion call: `return (1.11 * calcProfit(balance, years - 1));`. It adds one year of 11% profit and reduces `years` by 1 until it reaches 0.
2. Expansion phase:

   ```text
   1.11 * calcProfit(100000, 2)
   1.11 * calcProfit(100000, 1)
   1.11 * calcProfit(100000, 0)
   return 100000 (base case)
   ```

   Substitution phase:

   ```text
   return 1.11 * 100000 = 111000
   return 1.11 * 111000 = 123210
   return 1.11 * 123210 = 136763.1
   ```

   The program prints `136763.10000000003`. The extra digits come from `double` rounding.
3. `calcProfit(100000,0)` = 100000.0, because the base case returns the balance. `calcProfit(100000,1)` = 111000.0 (1.11 * 100000). The program printed `100000.0` and `111000.00000000001`. The tiny difference is `double` rounding.
4. Added `calcProfit2()` with a `percent` parameter (see final code).

| Initial balance | Percent | Years | Final balance      |
| --------------- | ------- | ----- | ------------------ |
| 100000          | 5%      | 3     | 115762.5           |
| 100000          | 10%     | 3     | 133100.00000000003 |

   The 10% result is about 17337.5 higher than the 5% result. A higher percentage gives a larger balance, and the difference grows with more years because the profit is added to the balance each year.

final code:

```java
import java.util.Scanner;

public class exp3 {

    static double calcProfit(double balance, int years){
        if (years == 0) {
            return  (balance);
        } else {
            return (1.11 * calcProfit(balance, years -1));
        }
    }

    static double calcProfit2(double balance, int years, double percent){
        if (years == 0) {
            return (balance);
        } else {
            return ((1 + percent / 100) * calcProfit2(balance, years - 1, percent));
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double initBal;
        int years;

        System.out.println("init balance ampount: ");
        initBal = sc.nextDouble();
        System.out.println("invest duration(years): ");
        years = sc.nextInt();

        System.out.println("bal after " + years + " years: ");
        System.out.println(calcProfit(initBal, years));

        System.out.println("5%: " + calcProfit2(100000, 3, 5));
        System.out.println("10%: " + calcProfit2(100000, 3, 10));
    }
}
```

## Assignment

### task 1

```java
import java.util.Scanner;

  

public class task1 {

    static int sumRecursive(int n, int term) {

        if (n == 1) {

            System.out.print(term);

            return term;

        } else {

            System.out.print(term + " + ");

            return term + sumRecursive(n - 1, term + 2);

        }

    }

  

    static int sumIterative(int n, int start) {

        int sum = 0;

        int term = start;

        for (int i = 1; i <= n; i++) {

            System.out.print(term);

            if (i < n) {

                System.out.print(" + ");

            }

            sum += term;

            term += 2;

        }

        return sum;

    }

  

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

  

        System.out.print("Enter attendance number: ");

        int attendance = sc.nextInt();

        int start = (attendance % 2 == 1) ? 1 : 2;

  

        int n;

        do {

            System.out.print("Enter N: ");

            n = sc.nextInt();

        } while (n < 1);

  

        System.out.println("Recursive:");

        int resultRec = sumRecursive(n, start);

        System.out.println(" = " + resultRec);

  

        System.out.println("Iterative:");

        int resultIter = sumIterative(n, start);

        System.out.println(" = " + resultIter);

    }

}
```

### task 2

```java
import java.util.Scanner;

public class task2 {
    static double discountRecursive(double price, int stage, int total) {
        if (stage > total) {
            return price;
        } else {
            double newPrice = price * 0.9;
            System.out.printf("Price after discount stage %d: Rp%.2f%n", stage, newPrice);
            return discountRecursive(newPrice, stage + 1, total);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the initial price: ");
        double price = sc.nextDouble();
        System.out.print("Enter the number of discount stages: ");
        int stages = sc.nextInt();

        double finalPrice = discountRecursive(price, 1, stages);
        System.out.printf("Final price: Rp%.2f%n", finalPrice);
    }
}
```

---
## repo

[repo](https://github.com/70AthDH/jobsheet-16-recursive-function)


