# JOBSHEET 1D ARRAYS, 2D ARRAYS, AND FUNCTIONS

Name: Athaaullah Dhiyaaul Haq

Class: 1I TI

NIM: 264107020187

---

## Experiment list

- [Assignment 1](#assignment-1)

---

## Practicum

### Assignment 1

**Objective**

- Store five speed test results in a 1D array and count the failed tests.
- Split the logic into `calculateAverage` and `determineStatus`, both called from `main`.

**Step-by-step Explanation**

`main` reads five values into the `testResults` array with a `for` loop. Every value of `0` increases `failedCount`, then the failed count is printed.

`calculateAverage` sums all values and divides by `testResults.length - failedCount`. It returns `0` when every test failed.

`determineStatus` returns `ACCEPTABLE` if the average is `>= 20`, otherwise `NOT ACCEPTABLE`.

**Output / Result**

Sample input from the jobsheet: 25, 0, 30, 20, 0.

```text
Test #1 (Mbps): 25
Test #2 (Mbps): 0
Test #3 (Mbps): 30
Test #4 (Mbps): 20
Test #5 (Mbps): 0
Failed tests: 2
avrg score: 25.0
status: ACCEPTABLE
```

**Answers to Basic Questions**

Question

1. Store five test results in an array and count the failed tests.
2. Calculate the average of the successful tests only.
3. Display the status using a function.

Answer

1. `double[] testResults = new double[5]` stores the values. `failedCount` increases whenever a value equals `0`.
2. `calculateAverage` sums all values, which is safe because failed tests are `0`. It divides by the successful tests (`length - failedCount`) and returns `0` if all tests failed.
3. `determineStatus` returns `ACCEPTABLE` for an average `>= 20`. The original code returned `pass` / `not pass`, which did not match the jobsheet, so the return values are fixed below.

final code:

```java
public static String determineStatus(double calculateAverage) {
    if (calculateAverage >= 20) {
        return "ACCEPTABLE";
    } else {
        return "NOT ACCEPTABLE";
    }
}
```

### Assignment 2

**Objective**

- Store the names and 5-day working hours of several employees in a 2D array.
- Use `findMaxHours` and `determineOvertimeStatus`, both called from `main` for each employee.

**Step-by-step Explanation**

`main` reads the number of employees, then creates `hours[EplCount][5]` (row = employee, column = day), `names`, and `daysTot`. A nested `for` loop reads the name and the 5 daily hours of each employee. A `while` loop rejects hours outside `0-12` and asks again for the same day.

A second loop adds each row into `total` and each column into `daysTot[j]`. It then calls `findMaxHours` for the highest daily hours, and `determineOvertimeStatus` for the status (`OVERTIME` if total `> 40`).

A last loop finds the day with the highest total in `daysTot`. The program prints the 5 daily totals and that day number.

**Output / Result**

Sample input from the jobsheet: Sari (8, 9, 10, 8, 9) and Joko (7, 8, 8, 6, 8).

```text
Sari	10	OVERTIME
Joko	8	NO OVERTIME
15	17	18	14	17	3
```

**Answers to Basic Questions**

Question

1. Store the names and working hours of all employees in a 2D array.
2. Validate working hours (`0-12`).
3. Display the max hours and overtime status per employee.
4. Display the total hours per day and the day with the highest total.
5. Create the functions `findMaxHours` and `determineOvertimeStatus`.

Answer

1. `int[][] hours = new int[EplCount][5]` stores the hours (row = employee, column = day). A separate `String[] names` stores the names.
2. A `while (value < 0 || value > 12)` loop prints `Invalid hours, please try again!` and reads the same day again until the value is valid.
3. `findMaxHours(hours[i])` returns the highest value in the row. `determineOvertimeStatus(total)` returns the status. Sari: max 10, total 44, `OVERTIME`. Joko: max 8, total 37, `NO OVERTIME`.
4. `daysTot[j]` accumulates each column: 15, 17, 18, 14, 17. The highest is day 3.
5. Both functions are called from `main` inside the employee loop. The original code had three errors, fixed below:
   - The inner loop used `j < i + 1`, so employee 1 got only 1 day and employee 2 only 2. It must be `j < 5`.
   - The statuses were `overtime` / `not overtime` instead of `OVERTIME` / `NO OVERTIME`.
   - The functions were named `findmaxH` and `otStatus`.

final code:

```java
import java.util.Scanner;

public class employe_02 {
    public static void main(String[] args) {
        Scanner MyEyes = new Scanner(System.in);

        int EplCount;
        int value;

        System.out.println("input how many employe: ");
        EplCount = MyEyes.nextInt();

        int[][] hours = new int[EplCount][5];
        String[] names = new String[EplCount];
        int[] daysTot = new int[5];

        for (int i = 0; i < EplCount; i++) {
            System.out.println("input employee name: ");
            names[i] = MyEyes.next().trim();
            for (int j = 0; j < 5; j++) {
                System.out.println("input how many hours: ");
                value = MyEyes.nextInt();
                while (value < 0 || value > 12) {
                    System.out.println("Invalid hours, please try again!");
                    value = MyEyes.nextInt();
                }
                hours[i][j] = value;
            }
        }
        for (int i = 0; i < EplCount; i++) {
            int total = 0;
            for (int j = 0; j < 5; j++) {
                total += hours[i][j];
                daysTot[j] += hours[i][j];
            }
            int maxHours = findMaxHours(hours[i]);
            String status = determineOvertimeStatus(total);
            System.out.println(names[i] + "\t" + maxHours + "\t" + status);
        }

        int maxday = 0;
        for (int i = 0; i < 5; i++) {
            if (daysTot[i] > daysTot[maxday]) {
                maxday = i;
            }
        }
        System.out.println(daysTot[0] + "\t" + daysTot[1] + "\t" + daysTot[2] + "\t" + daysTot[3] + "\t" + daysTot[4] + "\t" + (maxday + 1));
    }

    public static int findMaxHours(int[] row) {
        int maxval = row[0];
        for (int i = 1; i < 5; i++) {
            if (row[i] > maxval) {
                maxval = row[i];
            }
        }
        return maxval;
    }

    public static String determineOvertimeStatus(int total) {
        if (total > 40) {
            return "OVERTIME";
        } else {
            return "NO OVERTIME";
        }
    }
}
```
### Assignment 3

**Objective**

- Read student scores with validation and loop while the user answers `y`.
- Use `calculateFinalGrade` and `determineStatus`, both called from `main`.

**Step-by-step Explanation**

`main` uses a `do-while` loop, so at least one student is always entered. Each round reads the name, Quiz, Midterm, Final Exam, and 5 Assignment scores. The Assignment scores are summed in a `for` loop and averaged.

`readScore` rejects any score outside `0-100` and asks again.

`calculateFinalGrade` returns `35% Quiz + 15% Midterm + 30% Final Exam + 20% average Assignment`. `determineStatus` returns `PASS` if the grade is `> 50`, otherwise `FAIL`.

The counters for total, passed, and failed students are updated every round and printed at the end.

**Output / Result**

Assumed input: Sari (Quiz 80, Midterm 70, Final 90, Assignments 80, 90, 70, 100, 60) and Joko (Quiz 40, Midterm 50, Final 30, Assignments all 50).

```text
Sari	81.5	PASS
Joko	40.5	FAIL
Total students: 2
Passed: 1
Failed: 1
```

**Answers to Basic Questions**

Question

1. Enter the scores for each student and validate them.
2. Calculate the Final Grade and the status using two functions.
3. Display the number of students, passed, and failed.

Answer

1. `readScore` repeats until the value is between `0` and `100`. The 5 Assignment scores are read in a `for` loop and averaged.
2. `calculateFinalGrade` applies the weights `0.35`, `0.15`, `0.30`, and `0.20`. `determineStatus` returns `PASS` if `fg > 50`, otherwise `FAIL`.
3. `totalStudents` increases every round. `passCount` or `failCount` increases based on the status. All three are printed after the loop ends.

final code:

```java
import java.util.Scanner;

public class StudentGrade02 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int totalStudents = 0;
        int passCount = 0;
        int failCount = 0;
        String again;

        do {
            System.out.print("Name: ");
            String name = sc.next();

            double quiz = readScore(sc, "Quiz");
            double midterm = readScore(sc, "Midterm");
            double finalExam = readScore(sc, "Final Exam");

            double assignmentTotal = 0;
            for (int i = 0; i < 5; i++) {
                assignmentTotal += readScore(sc, "Assignment " + (i + 1));
            }
            double avgAssignment = assignmentTotal / 5;

            double fg = calculateFinalGrade(quiz, midterm, finalExam, avgAssignment);
            String status = determineStatus(fg);
            System.out.printf("%s\t%.1f\t%s%n", name, fg, status);

            totalStudents++;
            if (status.equals("PASS")) {
                passCount++;
            } else {
                failCount++;
            }

            System.out.print("Add another student? (y/n): ");
            again = sc.next();
        } while (again.equalsIgnoreCase("y"));

        System.out.println("Total students: " + totalStudents);
        System.out.println("Passed: " + passCount);
        System.out.println("Failed: " + failCount);

        sc.close();
    }

    public static double readScore(Scanner sc, String label) {
        System.out.print(label + " (0-100): ");
        double score = sc.nextDouble();
        while (score < 0 || score > 100) {
            System.out.println("Invalid score, please try again!");
            System.out.print(label + " (0-100): ");
            score = sc.nextDouble();
        }
        return score;
    }

    public static double calculateFinalGrade(double quiz, double midterm, double finalExam, double avgAssignment) {
        return 0.35 * quiz + 0.15 * midterm + 0.30 * finalExam + 0.20 * avgAssignment;
    }

    public static String determineStatus(double fg) {
        if (fg > 50) {
            return "PASS";
        } else {
            return "FAIL";
        }
    }
}
```
