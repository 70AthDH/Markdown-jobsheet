# loops 1

  

## Objectives

  

* Students are able to explain the syntax for writing loop programs (for, while, and dowhile).

* Students are able to implement loop flowcharts using the Java programming language.

  

### Practical Exercise

  

#### Experiment 1

  

1. The first one is initialzation ``` int i = 1 ```, second is condition ``` i <= 10```, last is update ```i++```.

2. The reason why the highest is initialize to the lowest score (0) so that any valid anser will be greater than it, ensuring the first comparison correctly updates tothe lowest score. And the reverse aplied to the lowest.

  

3. ```java if (score > highest) {highest = score;} if (score < lowest) {lowest = score;}``` the first if check if the score is greater than highest and update the highest score. The second if check the score of lowest and update it.

4. the modified code

  

```java

import java.util.Scanner;

  

public class siakadFor02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double score, highest = 0, lowest = 100;

        int pass = 0, notpass = 0;

        for (int i = 1; i <= 10; i++) {

            System.out.print("Enter score for student " + i + ": ");

            score = sc.nextDouble();

  

            if (score > highest) {

                highest = score;

            }

            if (score < lowest) {

                lowest = score;

            }

            if (score >= 60){

                pass++;

            } else {

                notpass++;

            }

        }

        if (pass >= 1){

            System.out.println("student that pass: " + pass );

        }

        if(notpass >= 1) {

            System.out.println("Student not pass: " + notpass);

        }

        System.out.println("Highest score: " + highest);

        System.out.println("Lowest score: " + lowest);

    }

}

  

```

  

#### Experiment 2

  

1. a is used as a boolean that check for negative or greater as an invalid input. b is used to skipp the other statement.

2. so it can track the the student index acurately. if its place in beginning the loops will be lest acurate as the increment start before input

3. it will run 19 time

4. done

  

#### Experiment 3

  

1. It is executed 1 time because a do-while loop always executes its code block at least once before evaluating the condition or encountering a break statement.

2. An explicit break statement triggered when the customer name equals "cancel" (checked via customerName.equalsIgnoreCase("cancel")).

3. it creates an infinite loop, allowing the program to continue running continuously until an internal condition (break) explicitly terminates it.

4. Because loop control is handled dynamically by user input (sc.nextLine()) and an explicit break statement inside the loop body rather than a traditional numeric counter variable.

  

## github repo

  

[jobsheet-repo](https://github.com/70AthDH/programmingfundamentals-jobsheet7)