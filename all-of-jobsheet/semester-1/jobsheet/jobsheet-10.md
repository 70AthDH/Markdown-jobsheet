# Loop 2

  

## objective

  

* Understand the concept of nested loops in algorithms

* Understand the flow of nested loops

* Recognize the syntax of nested loops

* Be able to apply nested loops to solve a simple case study

  

### Practicum

  

#### Experiment 1

  

1. it will print 6 star

2. the loops will run for 4 times

3. the modified part will be ```java for (int i = 1; i <= n; i += 2) {    System.out.print(i + " ");}```

4. for a positive input i satrt at 1. decrimenting i makes i values 1, 0,-1, -2, ... since all negative nu ber are alaways less or equal ro n (1<5), the condition never be false, making inf loops.

  

#### Experiment 2

  

1. i control the outer loopes while j control the inner loops

2. outer loops will loop 4 time while iner loops do 28 time, while the out statement execute 28 times

3. The output grid dimensions will be transposed/inverted: instead of 3 rows of 6 stars, it will print 6 rows of 3 stars.

4. Removing System.out.println(); stops the cursor from moving to a new line after completing a row. As a result, all stars across all rows will print on a single long horizontal line.

5. modified into

  

```java

import java.util.Scanner;

  

public class Rectangle02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of rows: ");

        int rows = sc.nextInt();

        System.out.print("Enter the number of columns: ");

        int columns = sc.nextInt();

  

        for (int i = 1; i <= rows; i++) {

            for (int j = 1; j <= columns; j++) {

                System.out.print("#");

            }

            System.out.println();

        }

        sc.close();

    }

}

```

  

#### Experiment 3

  

1. The first iteration i = 0 outputs an empty line with 0 stars because j < i 0 < 0 is false. All characters are printed on a single line because there is no System.out.println() line break inside the outer loop.

  

   the fix: Add System.out.println(); after the inner while loop finishes and change initialization of $i$ to int i = 1; so it starts by printing 1 star on the first row.

2. Roles: i tracks the current row index/number of stars to print, and j counts the stars printed in the current row. Why reset $j$: Resetting j = 0 (or j = 1) ensures that the inner loop starts counting from 0 again for every new row. If $j$ is not reset: The inner loop condition ($j < i$) will fail immediately on subsequent rows because $j$ retains its incremented value from the previous row, causing only the first line of stars to be printed.

3. Initialization: Set $i = n$ (start with $n$ stars on the first row of the inverted section). Condition: Change condition to $i >= 1$ (loop until 1 star is printed).  Update: Change update step to $i--$ (decrement row count after each line)

  

#### Experiment 4

  

1. totalScore must be reset to 0 at the start of each group iteration to calculate that specific group's total score independently. highestAverage tracks the maximum average encountered across all groups so far. Resetting it inside the loop would lose the historical maximum from previous groups.

2. 6 times in total

3. Integer division truncates (discards) the fractional decimal part.

4. Initializing with -1 ensures that even if all groups score 0.0, the first group will still be properly recorded as the best group ($0.0 > -1.0$).

5. Outer Loop (WHILE): Iterates through each group from 1 to numGroups. Middle Loop (FOR): Iterates through each grader from 1 to numGraders for the current group. Inner Loop (DO-WHILE): Handles input validation to re-prompt the user continuously until a score within the range $[0, 100]$ is entered.

  

## repo

[jobsheet-repo](https://github.com/70AthDH/daspro-jobsheet8)