
# jobsheet: Array

  

* name: Athaaullah Dhiyaaul Haq

* nim: 264107020187

* class/no: 1I/02

  

---

  

## Objective

  

* Students are able to understand the concept of one-dimensional arrays and how to declare, initialize,

and access their elements in the Java programming language.

* Students are able to write programs that use one-dimensional arrays to store and process data,

including the use of for and foreach loops.

* Students are able to apply arithmetic operations to array elements, such as calculating the total,

average, highest value, and lowest value.

* Students are able to apply simple searching and sorting algorithms to one-dimensional arrays.

* Students are able to apply one-dimensional arrays to solve case studies that are relevant to campus

life and everyday situations.

  

## Practicum

  

### Experiment 1

  

#### The code

  

```java

import java.util.Arrays;

  

public class numArray02 {

    public static void main(String[] args) {

        int[] num = new int[4];

        num[0]=5;

        num[1]=13;

        num[2]=-7;

        num[3]=17;

  

        for (int i = 0; i < num.length; i++){

            System.out.println("num["+i+"] = "+ num[i]); // s.out the inside of the array one by one with how the containg work

        }

        for (int nums : num){

            System.out.println(nums);   // s.out individual inside of the array

        }

        System.out.println(Arrays.toString(num));   // turn the arry into a string

    }

}

```

  

#### question

  

1. If the elements of the numbers array are changed to 5.0, 12867, 7.5, 2000000, what happens? Why

does this happen?

2. Modify the program above by initializing the array elements at the same time the array is declared

(without new int[4] and without filling the elements one by one).

3. Change the display statement in step 4 to the following: System.out.println("numbers[" + i + "] = " +

numbers[i] + ", doubled = " + (numbers[i] * 2)); What is the output of the program? Explain the

meaning of the statement.

4. If the condition in the for loop above is changed to i <= 4, what is the output of the program? Why?

5. What is the difference between displaying an array using a for loop, a foreach loop, and

Arrays.toString() in step 5? When should each one be used?

  

#### Answer

  

1. An error occurs

2. snip

  

```java

 double[] num = {5.0, 12867, 7.5, 2000000};

 ```

  

1. snip

  

```java

numbers[0] = 5, doubled = 10 numbers[1] = 12867, doubled = 25734

```

  

1. compile normla buut throw runtime exception. when loop is i<=4, the loop try to execute i =4 to acces num[4] wich does not exist

2. for loop provide explicit acce sto the index var i. foreach loop Iterates directly over values without index variables. array2string make then num into string

  

### Experiment 2

  

#### The code

  

```java

import java.util.Scanner;

  

public class scorearray02 {

    public static void main(String[] args) {

        int[] fscore = new int[10];

        Scanner sc = new Scanner(System.in);

  

        // Input loop

        for (int i = 0; i < fscore.length; i++) {

            System.out.print("Enter the score for student #" + (i + 1) + ": ");

            fscore[i] = sc.nextInt();

        }

  

        // Output loop

        for (int i = 0; i < fscore.length; i++) {

            String stats = (fscore[i] > 70) ? "pass" : "fail";

            System.out.println("Student #" + (i + 1) + ": " + fscore[i] + " (" + stats + ")");

        }

        sc.close();

    }

}

```

  

#### Q

  

1. What does the condition i < finalScores.length in the loop above mean?

2. Modify the program so that it displays only the scores of students who passed (score > 70), without

displaying those who failed. Explain the flow of the program!

3. Change the loops in steps 4 and 5 from for loops to foreach loops. Can all parts of the program be

converted to foreach? Explain which parts can and cannot be converted, along with the reasons.

4. Modify the program so that it also calculates and displays the number of students who passed and

the number of students who failed at the end of the program.

  

#### A

  

1. check if i is less than 10

2. mod

  

```java

 for (int i = 0; i < fscore.length; i++) {

    if (fscore[i] > 70) {

        System.out.println("Student #" + (i + 1) + ": " + fscore[i] + " (pass)");

    }

}

 ```

  

1. mod

  

```java

int studentNum = 1;

for (int score : fscore) {

    String stats = (score > 70) ? "pass" : "fail";

    System.out.println("Student #" + studentNum + ": " + score + " (" + stats + ")");

    studentNum++;

}

```

  

1. mod

  

```java

import java.util.Scanner;

  

public class scorearray02 {

    public static void main(String[] args) {

        int[] fscore = new int[10];

        int passCount = 0;

        int failCount = 0;

        Scanner sc = new Scanner(System.in);

  

        for (int i = 0; i < fscore.length; i++) {

            System.out.print("Enter the score for student #" + (i + 1) + ": ");

            fscore[i] = sc.nextInt();

        }

  

        for (int i = 0; i < fscore.length; i++) {

            if (fscore[i] > 70) {

                System.out.println("Student #" + (i + 1) + ": " + fscore[i] + " (pass)");

                passCount++;

            } else {

                System.out.println("Student #" + (i + 1) + ": " + fscore[i] + " (fail)");

                failCount++;

            }

        }

  

        System.out.println("\n--- Summary ---");

        System.out.println("Total Passed: " + passCount);

        System.out.println("Total Failed: " + failCount);

        sc.close();

    }

}

```

  

### Experiment 3

  

#### the code

  

```java

import java.util.Scanner;

public class avgscr02{

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        int[] studentScores = new int[10];

        int total = 0;

        double average;

  

        for (int i = 0; i < studentScores.length; i++) {        // to input student score

            System.out.print("Enter the score for student #" + (i + 1) + ": ");

            studentScores[i] = input.nextInt();

            total += studentScores[i];

            }

        System.out.println("-------------------------------------------------");//to check who pass on score above 70

        for (int i = 0; i < studentScores.length; i++){

            if(studentScores[i] > 70){

                System.out.println("student #" + (i+1) + ": " + " pass");

            }

        }

        System.out.println("-------------------------------------------------");

        average = (double) total / studentScores.length; // to calculate the avg score

        System.out.println("Total score: " + total);

        System.out.println("Average: " + average);

  

        int highest = studentScores[0];

        int lowest = studentScores[0];

        for (int i = 1; i < studentScores.length; i++) {

            if (studentScores[i] > highest) highest = studentScores[i]; // to make a new highest

            if (studentScores[i] < lowest) lowest = studentScores[i]; // to make new lowest

        }

        System.out.println("Highest score: " + highest); // output

        System.out.println("Lowest score: " + lowest);

        String grade;

        if(average>=85){

            grade = "Exelent";

        } else if(average>=70){

            grade="Good";

        } else {

            grade="need improvement";

        }

        System.out.println("Class grade: " + grade);

  

    }

}

```

  

#### q

  

1. Modify the code above so that it displays the number of students who passed, that is, students whose score is greater than 70 (> 70)[cite: 10].

2. Modify the program above so that it accepts the number of array elements from user input (not always 10), while still calculating the total, average, highest value, and lowest value correctly[cite: 10].

3. Why is `(double) total / studentScores.length` used in the average calculation instead of simply `total / studentScores.length`? Explain![cite: 10]

  

#### a

  

1. added

  

```java

import java.util.Scanner;

  

public class avgscr0202 {

    public static void main(String[] args) {

        int[] studentScores = new int[10];

        int total = 0;

        int passedCount = 0;

        double average;

        Scanner input = new Scanner(System.in);

  

        for (int i = 0; i < studentScores.length; i++) {

            System.out.print("Enter the score for student #" + (i + 1) + ": ");

            studentScores[i] = input.nextInt();

            total += studentScores[i];

            if (studentScores[i] > 70) {

                passedCount++;

            }

        }

  

        average = (double) total / studentScores.length;

        System.out.println("Total score: " + total);

        System.out.println("Average: " + average);

        System.out.println("Number of students who passed (> 70): " + passedCount);

  

        int highest = studentScores[0];

        int lowest = studentScores[0];

        for (int i = 1; i < studentScores.length; i++) {

            if (studentScores[i] > highest) {

                highest = studentScores[i];

            }

            if (studentScores[i] < lowest) {

                lowest = studentScores[i];

            }

        }

  

        System.out.println("Highest score: " + highest);

        System.out.println("Lowest score: " + lowest);

  

        String gradeCategory;

        if (average >= 85) {

            gradeCategory = "EXCELLENT";

        } else if (average >= 70) {

            gradeCategory = "GOOD";

        } else {

            gradeCategory = "NEEDS IMPROVEMENT";

        }

        System.out.println("Class grade: " + gradeCategory);

    }

}

```

  

2. mod

  

```java

import java.util.Scanner;

  

public class avgscr02 {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

  

        System.out.print("Enter the number of students: ");

        int count = input.nextInt();

  

        int[] studentScores = new int[count];

        int total = 0;

        double average;

  

        for (int i = 0; i < studentScores.length; i++) {

            System.out.print("Enter the score for student #" + (i + 1) + ": ");

            studentScores[i] = input.nextInt();

            total += studentScores[i];

        }

  

        average = (double) total / studentScores.length;

        System.out.println("Total score: " + total);

        System.out.println("Average: " + average);

  

        int highest = studentScores[0];

        int lowest = studentScores[0];

        for (int i = 1; i < studentScores.length; i++) {

            if (studentScores[i] > highest) {

                highest = studentScores[i];

            }

            if (studentScores[i] < lowest) {

                lowest = studentScores[i];

            }

        }

  

        System.out.println("Highest score: " + highest);

        System.out.println("Lowest score: " + lowest);

  

        String gradeCategory;

        if (average >= 85) {

            gradeCategory = "EXCELLENT";

        } else if (average >= 70) {

            gradeCategory = "GOOD";

        } else {

            gradeCategory = "NEEDS IMPROVEMENT";

        }

        System.out.println("Class grade: " + gradeCategory);

    }

}

```

  

3. Because total and studentScores.length are both integers (int), total / studentScores.length performs integer division and truncates any decimal fraction (for example, 712 / 10 becomes 71 instead of 71.2). Casting total to double before the division promotes the operation to floating-point arithmetic, preserving the exact decimal value.

  

### Experiment 4

  

#### code

  

```java

public class managescore02 {

    public static void main(String[] args) {

        int[] scores = {78, 65, 90, 55, 88, 72};

        int key = 90;

        boolean found = false;

  

        for (int i = 0; i < scores.length; i++) {

            if (scores[i] == key) {

                System.out.println("Score " + key + " was found at index " + i);

                found = true;

                break;

            }

        }

  

        if (!found) {

            System.out.println("Score " + key + " was not found.");

        }

    }

}

```

  

#### q

  

1. Explain the meaning of the `break;` statement in the Part A code above![cite: 11]

2. Modify the Part A code so that the program accepts, as user input, the number of elements in the scores array, the array contents, and a value (key) to search for, and then prints the index position of that value (key) in the array.

3. Modify the Part A program so that it displays the message "The value you are looking for was not found" in a more informative format when the value being searched for (key) does not exist in the array.[cite: 11]

4. Explain step by step how the bubble sort algorithm in Part B works, using the test data provided![cite: 11]

5. Modify the Part B program so that it sorts the array from the largest to the smallest value (descending), instead of from the smallest to the largest.[cite: 11]

  

#### a

  

1. The `break;` statement immediately exits the `for` loop as soon as the `key` is found in the array, preventing unnecessary checks on the remaining elements once a match has been located[cite: 10].

2. Modified

  

```java

import java.util.Scanner;

  

public class managescore02 {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

  

        System.out.print("Enter the number of elements in the scores array: ");

        int n = input.nextInt();

        int[] scores = new int[n];

  

        for (int i = 0; i < scores.length; i++) {

            System.out.print("Enter score #" + (i + 1) + ": ");

            scores[i] = input.nextInt();

        }

  

        System.out.print("Enter the value (key) to search for: ");

        int key = input.nextInt();

  

        boolean found = false;

        for (int i = 0; i < scores.length; i++) {

            if (scores[i] == key) {

                System.out.println("Score " + key + " was found at index " + i);

                found = true;

                break;

            }

        }

  

        if (!found) {

            System.out.println("Score " + key + " was not found.");

        }

    }

}

  

3. mod

  

```java

import java.util.Scanner;

  

public class managescore02 {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        int[] scores = {78, 65, 90, 55, 88, 72};

  

        System.out.print("Enter the value (key) to search for: ");

        int key = input.nextInt();

  

        boolean found = false;

        for (int i = 0; i < scores.length; i++) {

            if (scores[i] == key) {

                System.out.println("Score " + key + " was found at index " + i + ".");

                found = true;

                break;

            }

        }

  

        if (!found) {

            System.out.println("The value you are looking for was not found (searched key: " + key + " across " + scores.length + " scores).");

        }

    }

}

```

  

4. Bubble sort works by repeatedly comparing two adjacent numbers and swapping them if the left number is bigger than the right number, pushing the largest unsorted value to the end on each pass:

  

- Start: [78, 65, 90, 55, 88, 72]

  

- Pass 1: [65, 78, 55, 88, 72, 90] (90 moves to the end)

  

- Pass 2: [65, 55, 78, 72, 88, 90] (88 moves into place)

  

- Pass 3: [55, 65, 72, 78, 88, 90] (78 moves into place)

  

- Pass 4: [55, 65, 72, 78, 88, 90] (no swaps needed)

  

- Pass 5: [55, 65, 72, 78, 88, 90] (sorted from smallest to largest)

  

5. Change

  

```java

import java.util.Arrays;

  

public class managescore02 {

    public static void main(String[] args) {

        int[] scores = {78, 65, 90, 55, 88, 72};

  

        for (int i = 0; i < scores.length - 1; i++) {

            for (int j = 0; j < scores.length - 1 - i; j++) {

                if (scores[j] < scores[j + 1]) {

                    int temp = scores[j];

                    scores[j] = scores[j + 1];

                    scores[j + 1] = temp;

                }

            }

        }

  

        System.out.println(Arrays.toString(scores));

    }

}

```

  

### Assignment

  

```java

import java.util.Scanner;

  

public class cafe_order_app {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

  

        String[] menu = {"Fried Rice", "Fried Noodles", "Toast", "French Fries", "Pulled Tea", "Cappuccino", "Chocolate Ice"};

        int[] price = {15000, 13000, 10000, 12000, 8000, 18000, 20000};

  

        boolean run = true;

        String[] list = new String[100];

        int[] listprice = new int[100];

        int n = 0;

  

        do {

            System.out.println("=== CAFE MENU ===");

            for (int i = 0; i < menu.length; i++) {

                System.out.println("- " + menu[i] + " (Rp " + price[i] + ")");

            }

            System.out.println("---------------------------------");

  

            System.out.print("Search (or type 'exit' to finish): ");

            String search = input.nextLine().trim();

  

            if (search.equalsIgnoreCase("exit")) {

                run = false;

                break;

            }

  

            boolean found = false;

  

            for (int i = 0; i < menu.length; i++) {

                if (!search.equalsIgnoreCase(menu[i])) {

                    continue;

                } else {

                    found = true;

                    System.out.println("Price: Rp " + price[i]);

  

                    System.out.print("Buy? (y/n): ");

                    char buyor = input.nextLine().trim().toLowerCase().charAt(0);

  

                    if (buyor != 'y') {

                        break;

                    } else {

                        list[n] = menu[i];

                        listprice[n] = price[i];

                        n++;

                        System.out.println(menu[i] + " added to order!");

                        break;

                    }

                }

            }

  

            if (!found) {

                System.out.println("Wrong! Menu item not available.");

            }

  

            System.out.println();

        } while (run);

  

        int totalCost = 0;

        System.out.println("\n=== YOUR ORDER LIST ===");

        for (int i = 0; i < n; i++) {

            System.out.println((i + 1) + ". " + list[i] + " - Rp " + listprice[i]);

            totalCost += listprice[i];

        }

        System.out.println("---------------------------------");

        System.out.println("Total Cost: Rp " + totalCost);

    }

}

```

---

repo: 

[array](https://github.com/70AthDH/jobsheet-9-array)
