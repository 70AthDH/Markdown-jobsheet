# JOBSHEET 14 FUNCTIONS 1

Name: Athaaullah Dhiyaaul Haq

Class: 1I TI

NIM:264107020187

---

## Experiment list

- [Experiment 1](#experiment-1)

---

## Practicum

### Experiment 1

**Objective**

- Create a static function without parameters in Java.
- Call that function from `main`.

**Step-by-step Explanation**

The `Menu()` function is `public static void` and has no parameters. It only prints the cafe menu with `System.out.println`, so it returns nothing.

The `main` function is where the program starts. It calls `Menu()`, which makes the program jump into the function, print the menu, and return to `main`.

**Output / Result**

The program prints the cafe menu once.

```text
===== CAFE RESTAURANT MENU =====
1. Black Coffee  Rp 15,000
2. Cappuccino    Rp 20,000
3. Latte         Rp 22,000
4. Teh Tarik     Rp 12,000
5. Toast         Rp 10,000
6. Fried Noodles Rp 18,000
================================
Please choose the menu you would like.
```

**Answers to Basic Questions**

Question

1. Does a function without parameters always have to be of type `void`? Explain, then give one example of a parameterless function that returns a value in the cafe program.
2. Call `Menu()` three times in `main`. Compare it with writing the menu statements directly three times without a function: how many lines of code are needed in each approach? What are the benefits of using functions?
3. Remove the `static` keyword from `Menu()` and compile. What error message appears? Why does it occur?
4. Move `Menu()` below `main` and run it. Does the result change? Describe the execution flow, then explain why the order of functions in a class does not affect execution order.

Answer

1. No. `void` is only used when the function returns nothing. A parameterless function can return a value by using another return type and a `return` statement, for example:

   ```java
   public static int menuCount() {
       return 6;
   }
   ```

2. With a function: 9 lines for the `Menu()` body plus 3 call lines = 12 lines. Without a function: 9 lines × 3 = 27 lines. Benefits: less code, reusable, easier to read, and a change is made in one place only.
3. The error is `non-static method Menu() cannot be referenced from a static context`. `main` is static, so it runs without an object, and a non-static method can only be called through an object.
4. The result does not change. Flow: the JVM starts the program, finds `main`, runs the `Menu()` call, jumps into `Menu()`, prints the menu lines, returns to `main`, and the program ends. The order does not matter because the compiler reads the whole class first, and execution always starts at `main` and follows the calls, not the position of the code.

### Experiment 2

**Objective**

- Add parameters to a function so it can receive input values.
- Pass arguments from `main` to change the function's output.

**Step-by-step Explanation**

`Menu(String customerName, boolean isMember)` now takes two parameters. It prints a welcome message with the name, and prints the member discount line only when `isMember` is `true`. The rest is the same menu as Experiment 1.

`main` calls `Menu("Andi", true)`, then `Menu("Budi", false)`, to compare the results. The values given in the call are copied into the parameters.

**Output / Result**

`Menu("Andi", true)` prints the welcome message and the member line before the menu.

```text
Welcome, Andi!
You are a member, enjoy 10% off every purchase!
===== CAFE RESTAURANT MENU =====
...
```

`Menu("Budi", false)` prints only the welcome message, with no member line.

```text
Welcome, Budi!
===== CAFE RESTAURANT MENU =====
...
```

**Answers to Basic Questions**

Question

1. What is the purpose of parameters in a function? Explain using `customerName` and `isMember`, and compare `Menu("Andi", true)` with `Menu("Budi", false)`.
2. Explain the difference between a parameter and an argument using the declaration `Menu(String customerName, boolean isMember)` and the call `Menu("Andi", true)`.
3. Try `Menu()` and `Menu(true, "Andi")` one at a time. Write down each error. What rules must arguments follow?
4. Modify the program:
   a. Add the parameter `visitHour` (`int`). If it is between 14 and 16, display `"Happy Hour! 20% discount on all drinks"`.
   b. Read the name, member status (`y/n`), and visit hour from the keyboard with `Scanner`.
   c. Test for `"Budi"`, a member, arriving at `15:00`.
5. Write the output of the `changeName()` code. Why does changing `name` inside the function not affect `name` in `main`? Is a parameter the same as a variable in `main`?

Answer

1. Parameters let one function work with different input values, so the output depends on what is passed. `customerName` sets the name in the welcome message, and `isMember` decides whether the member line is shown. `Menu("Andi", true)` prints "Welcome, Andi!" and the member line. `Menu("Budi", false)` prints "Welcome, Budi!" without the member line.
2. Parameters are the variables in the declaration: `customerName` and `isMember`. Arguments are the actual values in the call: `"Andi"` and `true`. The arguments are copied into the parameters.
3. `Menu()` gives `method Menu in class cafe02 cannot be applied to given types; required: String,boolean; found: no arguments; reason: actual and formal argument lists differ in length`. `Menu(true, "Andi")` gives `incompatible types: boolean cannot be converted to String`. Arguments must match the parameters in number, order, and data type.
4. Final code:

   ```java
   import java.util.Scanner;

   public class cafe02 {

       public static void Menu(String customerName, boolean isMember, int visitHour) {
           System.out.println("Welcome, " + customerName + "!");
           if (isMember) {
               System.out.println("You are a member, enjoy 10% off every purchase!");
           }
           if (visitHour >= 14 && visitHour <= 16) {
               System.out.println("Happy Hour! 20% discount on all drinks");
           }
           System.out.println("===== CAFE RESTAURANT MENU =====");
           System.out.println("1. Black Coffee Rp 15,000");
           System.out.println("2. Cappuccino Rp 20,000");
           System.out.println("3. Latte Rp 22,000");
           System.out.println("4. Teh Tarik Rp 12,000");
           System.out.println("5. Toast Rp 10,000");
           System.out.println("6. Fried Noodles Rp 18,000");
           System.out.println("=====================");
           System.out.println("Please choose the menu you would like.");
       }

       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);

           System.out.print("Enter customer name: ");
           String customerName = sc.nextLine();

           System.out.print("Are you a member (y/n)? ");
           boolean isMember = sc.nextLine().trim().equalsIgnoreCase("y");

           System.out.print("Enter visit hour: ");
           int visitHour = sc.nextInt();

           Menu(customerName, isMember, visitHour);
           sc.close();
       }
   }
   ```

   Test with `Budi`, `y`, `15`:

   ```text
   Welcome, Budi!
   You are a member, enjoy 10% off every purchase!
   Happy Hour! 20% discount on all drinks
   ===== CAFE RESTAURANT MENU =====
   ...
   ```

5. Output:

   ```text
   Inside the function: Guest
   In main: Andi
   ```

   Java passes arguments by value, so the parameter `name` is a separate local variable holding a copy of the value. Changing it inside `changeName()` does not change `name` in `main`. So a parameter is not the same variable as one in `main`, even if they share a name.

### Experiment 3

**Objective**

- Create a function that returns a value using `return`.
- Store the returned value in a variable and use it in `main`.

**Step-by-step Explanation**

`calculateTotalPriceAttendanceNo(int menuChoice, int itemCount)` keeps the prices in an array, rejects menu numbers outside 1 to 6, and returns the price times the quantity.

`calculateDiscount(int total, String promoCode, boolean isMember)` adds the promo percent (50 or 30) and the member percent (10), then returns the discount amount. The total is multiplied by the percent before dividing by 100, so the integer result is not truncated.

`main` shows the menu, then loops with `do-while` so the user can order several menu items and the subtotals add up to `grandTotal`. After the loop it reads the promo code, calls `calculateDiscount`, and prints the total, the discount, and the amount to pay.

**Output / Result**

Assumed input: name `Andi`, member `y`, menu 1 × 2, then menu 3 × 1, promo code `DISCOUNT30`.

```text
Enter the menu number you want to order: 1
Enter the number of items you want to order: 2
Item subtotal: Rp30000
Order another menu item? (y/n): y

Enter the menu number you want to order: 3
Enter the number of items you want to order: 1
Item subtotal: Rp22000
Order another menu item? (y/n): n
Enter promo code (or press Enter for none): DISCOUNT30

===== ORDER SUMMARY =====
Total price: Rp52000
Discount amount: Rp20800
Total to be paid: Rp31200
```

The discount is 30% + 10% = 40% of 52000 = 20800.

**Answers to Basic Questions**

Question

1. State the return type and parameters of `calculateTotalPriceAttendanceNo`, and explain what each means in the cafe program. Compare it with the `void` function `Menu()`. When does a function need a return value?
2. Do two experiments and compare:
   a. Call `calculateTotalPriceAttendanceNo` without storing the return value in `totalPayment`.
   b. Delete the line `return totalPrice;` and compile.
   Which causes an error? What can you conclude about `return`?
3. Run the program with menu number `7`, then `0`. What error appears and why? Then modify the program so that:
   a. the user can order more than one type of menu item and the program shows the grand total;
   b. menu numbers outside `1` to `6` are rejected with `"Menu not available"`.
4. Create `calculateDiscount(int total, String promoCode, boolean isMember)` that returns the discount amount.
   a. `"DISCOUNT50"` gives 50%, `"DISCOUNT30"` gives 30%, otherwise display `"Invalid promo code"` and apply no promo discount.
   b. Members get an additional 10%.
   c. `main` shows the total price, the discount amount, and the total to pay.

Answer

1. The return type is `int`. `menuChoice` is the menu number chosen and `itemCount` is the number of portions ordered. `Menu()` is `void` because it only prints and gives nothing back. A function needs a return value when the caller needs the result for later use, such as the price in a calculation. It does not need one when it only performs an action such as printing.
2. a. No error. The returned value is simply discarded. b. Compile error: `missing return statement`. A function with a non-`void` return type must return a value of that type on every path, but the caller is not forced to use that value.
3. The error is `ArrayIndexOutOfBoundsException: Index 6 out of bounds for length 6`. Menu 7 gives index `7 - 1 = 6`, but the array `itemPrices` only has indexes 0 to 5. The fix is a range check (`menuChoice < 1 || menuChoice > 6`) that prints `"Menu not available"`, and a `do-while` loop that keeps asking "Order another menu item? (y/n)" while adding each subtotal to `grandTotal`. See the final code in answer 4, which covers both.
4. final code:

   ```java
   import java.util.Scanner;

   public class cafe02 {

       public static void Menu(String customerName, boolean isMember) {
           System.out.println("Welcome, " + customerName + "!");
           if (isMember) {
               System.out.println("You are a member, enjoy 10% off every purchase!");
           }
           System.out.println("===== CAFE RESTAURANT MENU =====");
           System.out.println("1. Black Coffee Rp 15,000");
           System.out.println("2. Cappuccino Rp 20,000");
           System.out.println("3. Latte Rp 22,000");
           System.out.println("4. Teh Tarik Rp 12,000");
           System.out.println("5. Toast Rp 10,000");
           System.out.println("6. Fried Noodles Rp 18,000");
           System.out.println("=====================");
           System.out.println("Please choose the menu you would like.");
       }

       public static int calculateTotalPriceAttendanceNo(int menuChoice, int itemCount) {
           int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};
           if (menuChoice < 1 || menuChoice > itemPrices.length) {
               System.out.println("Menu not available");
               return 0;
           }
           return itemPrices[menuChoice - 1] * itemCount;
       }

       public static int calculateDiscount(int total, String promoCode, boolean isMember) {
           int promoPercent = 0;
           if ("DISCOUNT50".equals(promoCode)) {
               promoPercent = 50;
           } else if ("DISCOUNT30".equals(promoCode)) {
               promoPercent = 30;
           } else {
               System.out.println("Invalid promo code");
           }

           int memberPercent = isMember ? 10 : 0;
           int totalDiscountPercent = promoPercent + memberPercent;

           // Multiply first before dividing by 100 to prevent integer truncation
           return (total * totalDiscountPercent) / 100;
       }

       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);

           System.out.print("Enter customer name: ");
           String customerName = sc.nextLine();

           System.out.print("Are you a member (y/n)? ");
           boolean isMember = sc.nextLine().trim().equalsIgnoreCase("y");

           Menu(customerName, isMember);

           int grandTotal = 0;
           String moreOrders;
           do {
               System.out.print("\nEnter the menu number you want to order: ");
               int menuChoice = sc.nextInt();

               if (menuChoice < 1 || menuChoice > 6) {
                   System.out.println("Menu not available");
               } else {
                   System.out.print("Enter the number of items you want to order: ");
                   int itemCount = sc.nextInt();
                   int subtotal = calculateTotalPriceAttendanceNo(menuChoice, itemCount);
                   grandTotal += subtotal;
                   System.out.println("Item subtotal: Rp" + subtotal);
               }

               System.out.print("Order another menu item? (y/n): ");
               moreOrders = sc.next();
           } while (moreOrders.equalsIgnoreCase("y"));

           sc.nextLine(); // consume trailing newline
           System.out.print("Enter promo code (or press Enter for none): ");
           String promoCode = sc.nextLine().trim();

           int discountAmount = calculateDiscount(grandTotal, promoCode, isMember);
           int amountToPay = grandTotal - discountAmount;

           System.out.println("\n===== ORDER SUMMARY =====");
           System.out.println("Total price: Rp" + grandTotal);
           System.out.println("Discount amount: Rp" + discountAmount);
           System.out.println("Total to be paid: Rp" + amountToPay);

           sc.close();
       }
   }
   ```

### Experiment 4

**Objective**

- Use a varargs parameter so a function can accept any number of arguments.
- Understand that a varargs parameter works like an array inside the function.

**Step-by-step Explanation**

`listVisitors(int tableNumber, String... visitorNames)` prints the table number, then loops through `visitorNames` and prints each name. The `String...` parameter accepts zero or more names.

`calculateTotalPurchase(int... prices)` adds up all the prices passed to it with a for-each loop and returns the sum.

`main` calls `listVisitors` with 3, 1, 4, and 0 names, and once with a `String[]` array. It then calls `calculateTotalPurchase` with 1, 3, and 5 prices.

**Output / Result**

The number of lines under each table depends on how many names were passed. Table 4 has no names, so only its heading is printed. Table 5 receives an array and prints its elements.

```text
Table 1 - Visitor Name List:
- Ali
- Budi
- Citra
Table 2 - Visitor Name List:
- Andi
Table 3 - Visitor Name List:
- Doni
- Eti
- Fahmi
- Galih
Table 4 - Visitor Name List:
Table 5 - Visitor Name List:
- Rina
- Sari

Total (1 item): Rp15000
Total (3 items): Rp47000
Total (5 items): Rp79000
```

**Answers to Basic Questions**

Question

1. Explain the notation `String... visitorNames`. How many arguments can be passed? Prove it by calling `listVisitors()` without arguments: is it a compile-time error, a run-time error, or does it run? What is the output?
2. `visitorNames` is treated as an array inside the function. Prove it by:
   a. Modifying `listVisitors` with a for-each loop.
   b. Running `String[] guests = {"Ali", "Budi", "Citra"}; listVisitors(guests);`
   What is the relationship between a varargs parameter and an array?
3. Change the function to `listVisitors(int tableNumber, String... visitorNames)`. Then compile these declarations:
   a. `(String... visitorNames, int tableNumber)`
   b. `(String... visitorNames, int... tableNumber)`
   State two rules for writing varargs parameters.
4. Create `calculateTotalPurchase(int... prices)` that returns the sum of the prices. Test it with `1`, `3`, and `5` arguments and display the results in `main`.

Answer

1. `String...` means the function accepts zero or more `String` arguments. Any number of arguments can be passed. Calling `listVisitors()` with no arguments gives no error and the program still runs. The output is only the heading `Visitor Name List:`, because `visitorNames` is an empty array (length 0).
2. a. For-each version:

   ```java
   for (String name : visitorNames) {
       System.out.println("- " + name);
   }
   ```

   b. `listVisitors(guests)` works and prints Ali, Budi, and Citra. A varargs parameter is an array: `visitorNames` has `.length`, can be looped, and an array can be passed directly in its place.
3. Both declarations give the compile error `varargs parameter must be the last parameter`. Rules: (1) the varargs parameter must be the last parameter; (2) a method can have only one varargs parameter.
4. `calculateTotalPurchase(15000)` returns 15000, `calculateTotalPurchase(15000, 20000, 12000)` returns 47000, and `calculateTotalPurchase(15000, 20000, 22000, 12000, 10000)` returns 79000. final code:

   ```java
   public class cafevisitors02 {

       static void listVisitors(int tableNumber, String... visitorNames) {
           System.out.println("Table " + tableNumber + " - Visitor Name List:");
           for (String name : visitorNames) {
               System.out.println("- " + name);
           }
       }

       static int calculateTotalPurchase(int... prices) {
           int total = 0;
           for (int price : prices) {
               total += price;
           }
           return total;
       }

       public static void main(String[] args) {
           listVisitors(1, "Ali", "Budi", "Citra");
           listVisitors(2, "Andi");
           listVisitors(3, "Doni", "Eti", "Fahmi", "Galih");
           listVisitors(4); // zero varargs arguments

           String[] guests = {"Rina", "Sari"};
           listVisitors(5, guests); // passing an array directly

           System.out.println("\nTotal (1 item): Rp" + calculateTotalPurchase(15000));
           System.out.println("Total (3 items): Rp" + calculateTotalPurchase(15000, 20000, 12000));
           System.out.println("Total (5 items): Rp" + calculateTotalPurchase(15000, 20000, 22000, 12000, 10000));
       }
   }
   ```

### Experiment 5

**Objective**

- Compare a program written without functions and with functions.
- Reuse one function inside another to avoid repeating a formula.

**Step-by-step Explanation**

The version without functions does everything in `main`: it reads the length, width, and height, then writes the area and volume formulas directly.

The version with functions splits the work. `calculateArea(length, width)` returns the area, `calculateVolume(height, a, b)` calls `calculateArea` and multiplies the result by the height, and `calculateCuboidSurfaceArea(length, width, height)` calls `calculateArea` three times. `main` reads the input, calls these functions, and prints the results. It also tests 3 cuboids stored in a 2D array.

**Output / Result**

Input: length = 4, width = 3, height = 5. Both versions give the same area (12) and volume (60). The with-functions version also prints the surface area.

```text
The area of the base rectangle is 12
The surface area of the cuboid is 94
The volume of the cuboid is 60
```

Test of 3 cuboids:

| Cuboid | Size (l×w×h) | Base Area | Surface Area | Volume |
| :--- | :---: | :---: | :---: | :---: |
| 1 | 4×3×5 | 12 | 94 | 60 |
| 2 | 2×6×4 | 12 | 88 | 48 |
| 3 | 7×2×3 | 14 | 82 | 42 |

**Answers to Basic Questions**

Question

1. Run both versions with length = 4, width = 3, height = 5. Is the output the same? Describe the execution order of the version with functions, including when `calculateArea` is called from inside `calculateVolume`.
2. Without running it, write the output of `FunctionTrace`, then explain the order of function calls on lines 18 to 21.
3. If the call `calculateVolume(height, length, width)` is changed to `calculateVolume(length, width, height)`, is the result different? Why? Give one other function whose result becomes wrong if the argument order is swapped. Can the compiler detect such a mistake? Compare with `Menu(true, "Andi")` in Experiment 2.
4. Add `calculateCuboidSurfaceArea(int length, int width, int height)` that uses `calculateArea`. Calculate the surface area and volume of 3 cuboids of different sizes. Compare with the version without functions: which is more concise and easier to fix if a formula is wrong?

Answer

1. Yes, the area is 12 and the volume is 60 in both versions. Execution order: `main` starts and reads length, width, and height. It calls `calculateArea(4, 3)`, which returns 12, and prints it. It then calls `calculateVolume(5, 4, 3)`. Inside it, `calculateArea(4, 3)` is called again and returns 12, then 12 × 5 = 60 is returned to `main` and printed.
2. Output:

   ```text
   8 6 4 2 
   3 1 
   ```

   Line 18: `multiplyByTwo(3)` returns 6, so `a = 6`. Line 19: `multiplyByTwo(1)` is evaluated first and returns 2, then `add(6, 2)` returns 8, so `b = 8`. Line 20: `display(8)` prints 8 6 4 2. Line 21: `add(8, -6)` returns 2, plus 1 is 3, and `display(3)` prints 3 1.
3. The result is not different here (still 60), because the function only multiplies and multiplication does not depend on order: `calculateArea(width, height) * length` = 3 × 5 × 4. Another example is `subtract(int a, int b)` or `divide(int a, int b)`: swapping the arguments gives a wrong result. The compiler cannot detect this when the swapped arguments have the same data type, because the code is still valid. `Menu(true, "Andi")` is caught as an error because `boolean` and `String` do not match the parameter types.
4. Both versions are shown below as final code. The with-functions version is more concise because each formula is written once and reused. It is also easier to fix: a wrong formula is corrected in one function and every call is fixed. Without functions, the formula is copied in many places and each copy must be changed.

   final code:

   ```java
   import java.util.Scanner;

   public class cuboidcalc02 {

       static int calculateArea(int length, int width) {
           return length * width;
       }

       static int calculateVolume(int height, int a, int b) {
           return calculateArea(a, b) * height;
       }

       static int calculateCuboidSurfaceArea(int length, int width, int height) {
           return 2 * (calculateArea(length, width)
                   + calculateArea(length, height)
                   + calculateArea(width, height));
       }

       public static void main(String[] args) {
           Scanner input = new Scanner(System.in);

           System.out.print("Enter the length: ");
           int length = input.nextInt();

           System.out.print("Enter the width: ");
           int width = input.nextInt();

           System.out.print("Enter the height: ");
           int height = input.nextInt();

           int area = calculateArea(length, width);
           int surfaceArea = calculateCuboidSurfaceArea(length, width, height);
           int volume = calculateVolume(height, length, width);

           System.out.println("The area of the base rectangle is " + area);
           System.out.println("The surface area of the cuboid is " + surfaceArea);
           System.out.println("The volume of the cuboid is " + volume);

           // Testing 3 cuboids of different sizes
           int[][] cuboids = {
               {4, 3, 5},
               {2, 6, 4},
               {7, 2, 3}
           };

           System.out.println("\n--- Testing 3 Cuboids ---");
           for (int i = 0; i < cuboids.length; i++) {
               int l = cuboids[i][0];
               int w = cuboids[i][1];
               int h = cuboids[i][2];
               System.out.println("Cuboid " + (i + 1) + " (" + l + "x" + w + "x" + h + "): "
                       + "Base Area = " + calculateArea(l, w)
                       + ", Surface Area = " + calculateCuboidSurfaceArea(l, w, h)
                       + ", Volume = " + calculateVolume(h, l, w));
           }

           input.close();
       }
   }
   ```

## Assignment

### Task 1

final code:

```java
import java.util.Scanner;

public class CubePyramid02 {
    static int squareArea(int s) {
        return s * s;
    }

    static int cubeVolume(int s) {
        return s * s * s;
    }

    static int cubeSurfaceArea(int s) {
        return 6 * squareArea(s);
    }

    static double squarePyramidVolume(int s, int h) {
        return squareArea(s) * h / 3.0; // 3.0 avoids integer truncation
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;
        do {
            System.out.println("\n=== CUBE & SQUARE PYRAMID ===");
            System.out.println("1. Square area");
            System.out.println("2. Cube volume");
            System.out.println("3. Cube surface area");
            System.out.println("4. Square pyramid volume");
            System.out.println("0. Exit");
            System.out.print("Choice: ");
            choice = sc.nextInt();

            if (choice >= 1 && choice <= 4) {
                System.out.print("Side: ");
                int s = sc.nextInt();
                int h = 0;
                if (choice == 4) {
                    System.out.print("Height: ");
                    h = sc.nextInt();
                }
                switch (choice) {
                    case 1 -> System.out.println("Square area = " + squareArea(s));
                    case 2 -> System.out.println("Cube volume = " + cubeVolume(s));
                    case 3 -> System.out.println("Cube surface area = " + cubeSurfaceArea(s));
                    case 4 -> System.out.printf("Pyramid volume = %.2f%n", squarePyramidVolume(s, h));
                }
            } else if (choice != 0) {
                System.out.println("Invalid choice.");
            }
        } while (choice != 0);
        System.out.println("Program finished.");
    }
}
```

---

### Task 2

final code:

```java
import java.util.Scanner;

public class WasteBank02 {
    static final double PRICE_PER_KG = 3000;

    static double[] inputDeposits(int n) {
        Scanner sc = new Scanner(System.in);
        double[] deposits = new double[n];
        for (int i = 0; i < n; i++) {
            System.out.print("Deposit weight of customer " + (i + 1) + " (kg): ");
            deposits[i] = sc.nextDouble();
        }
        return deposits;
    }

    static void displayDeposits(double[] deposits) {
        for (int i = 0; i < deposits.length; i++) {
            System.out.printf("Customer %d: %.2f kg%n", i + 1, deposits[i]);
        }
    }

    static double totalDeposits(double[] deposits) {
        double total = 0;
        for (double d : deposits) total += d;
        return total;
    }

    static double calculateBalance(double weight, double pricePerKg) {
        return weight * pricePerKg;
    }

    static int topDepositor(double[] deposits) {
        int top = 0;
        for (int i = 1; i < deposits.length; i++) {
            if (deposits[i] > deposits[top]) top = i;
        }
        return top;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Number of customers: ");
        int n = sc.nextInt();

        double[] deposits = inputDeposits(n);

        System.out.println("\n--- Deposits ---");
        displayDeposits(deposits);

        System.out.printf("%nTotal deposits: %.2f kg%n", totalDeposits(deposits));

        System.out.println("\n--- Balance (Rp" + (int) PRICE_PER_KG + "/kg) ---");
        for (int i = 0; i < n; i++) {
            System.out.printf("Customer %d: Rp%,.0f%n", i + 1,
                    calculateBalance(deposits[i], PRICE_PER_KG));
        }

        int top = topDepositor(deposits);
        System.out.printf("%nTop depositor: Customer %d (%.2f kg)%n", top + 1, deposits[top]);
    }
}
```

---

### Task 3

final code:

```java
import java.util.Scanner;

public class LaundrySummary02 {
    static String[] services;
    static int[] prices;
    static String[] days;

    static void inputData(int[][] data) {
        Scanner sc = new Scanner(System.in);
        for (int i = 0; i < data.length; i++) {
            for (int j = 0; j < data[i].length; j++) {
                System.out.print(services[i] + " - " + days[j] + " (kg): ");
                data[i][j] = sc.nextInt();
            }
        }
    }

    static void displayTable(int[][] data) {
        System.out.printf("%-14s%-10s", "Service", "Price/kg");
        for (String d : days) System.out.printf("%8s", d);
        System.out.println();
        for (int i = 0; i < data.length; i++) {
            System.out.printf("%-14s%-10d", services[i], prices[i]);
            for (int j = 0; j < data[i].length; j++) System.out.printf("%8d", data[i][j]);
            System.out.println();
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int w : data[serviceIndex]) total += w;
        return total;
    }

    static void displayTopService(int[][] data) {
        int top = 0;
        for (int i = 1; i < data.length; i++) {
            if (totalPerService(data, i) > totalPerService(data, top)) top = i;
        }
        System.out.println("Highest service: " + services[top]
                + " (" + totalPerService(data, top) + " kg)");
    }

    static int busiestDay(int[][] data) {
        int best = 0;
        int bestTotal = -1;
        for (int j = 0; j < data[0].length; j++) {
            int sum = 0;
            for (int i = 0; i < data.length; i++) sum += data[i][j];
            if (sum > bestTotal) {
                bestTotal = sum;
                best = j;
            }
        }
        return best;
    }

    static void displayIncome(int[][] data) {
        long grand = 0;
        for (int i = 0; i < data.length; i++) {
            long income = (long) totalPerService(data, i) * prices[i];
            grand += income;
            System.out.printf("%-14s: Rp%,d%n", services[i], income);
        }
        System.out.printf("%-14s: Rp%,d%n", "TOTAL", grand);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Number of services: ");
        int nService = sc.nextInt();
        System.out.print("Number of days: ");
        int nDays = sc.nextInt();
        sc.nextLine();

        services = new String[nService];
        prices = new int[nService];
        days = new String[nDays];

        for (int i = 0; i < nService; i++) {
            System.out.print("Name of service " + (i + 1) + ": ");
            services[i] = sc.nextLine();
            System.out.print("Price per kg for " + services[i] + ": ");
            prices[i] = sc.nextInt();
            sc.nextLine();
        }
        for (int j = 0; j < nDays; j++) days[j] = "Day " + (j + 1);

        int[][] data = new int[nService][nDays];
        inputData(data);

        System.out.println("\n--- Laundry Data ---");
        displayTable(data);

        System.out.println();
        for (int i = 0; i < nService; i++) {
            System.out.println("Total " + services[i] + ": " + totalPerService(data, i) + " kg");
        }

        System.out.println();
        displayTopService(data);
        System.out.println("Busiest day: " + days[busiestDay(data)]);

        System.out.println("\n--- Income ---");
        displayIncome(data);
    }
}
```

---

## Repo

[repo](https://github.com/70AthDH/jobsheet-11-function-1)

