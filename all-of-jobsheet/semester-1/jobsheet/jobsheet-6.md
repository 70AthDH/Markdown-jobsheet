# JOB SHEET 6: Nested If

  

---

  

Name: Athaaullah Dhiyaaul Haq

  

NIM: 264107020187

  

Class/Number: 1i/02

  

---

  

## Objective

  

1. Students can solve problems and case studies using nested selection statements.

2. Students can apply nested selection statements in Java programs.

3. Students can apply the logical operators &&, ||, and ! in selection structures.

  

## Labs activity

  

### Experiment 1 : Nested IF to Check Thesis Exam Requirements

  

```java

import java.util.Scanner;

  

public class NestedThesisExam02 {

    public static void main(String[] args) {

    Scanner sc = new Scanner(System.in);

    String message;

  

    System.out.println("has the student clear all penalty? (yes/no)");

    String nopenalty = sc.nextLine().trim();

    System.out.print("Enter the number of guidance sessions with Supervisor 1: ");

    int guidanceCount1 = sc.nextInt();

    System.out.print("Enter the number of guidance sessions with Supervisor 2: ");

    int guidanceCount2 = sc.nextInt();

  

    if (nopenalty.equalsIgnoreCase("yes")){

        if (guidanceCount1 >= 8 && guidanceCount2 >= 4) {

        message = "All requirements met. The student may register for the thesis exam";            

        } else if (guidanceCount1 < 8 && guidanceCount2 < 4) {

        message = "Failed! Guidance sessions with Supervisor 1 are below 8 and Supervisor 2 are below 4";

            } else if (guidanceCount1 < 8) {

            message = "Failed! Guidance sessions with Supervisor 1 have not reached 8";

            } else {

            message = "Failed! Guidance sessions with Supervisor 2 have not reached 4";

        }

    } else {

        message = "Failed! The student still has an outstanding penalty";

        }

        System.out.println(message);

    }    

}

```

  

1. What happens if the student answers "No" to the penalty-clearance question? Why?

2. Explain the meaning of the following code snippet!

  

```java

if (guidanceCount1 >= 8 && guidanceCount2 >= 4) {

```

  

3. Describe the full flow of checking the student's requirements from start to finish. Explain step by step for every condition!

  

### Answer Experiment 1

  

1. it will still run but the finnal output is "Failed! The student still has an outstanding penalty" as that what the else of the first if statement.

2. it will see if the variable of guidance count 1 and guidance count 2 is more or equal to 8 and 4.

3. for the first if statement it check if we input yes or no, after that it check the next if to see if the guidance 1 and 2 is more or equal to the requirement. then else if the requirement is below the requirement. now the last else if and f check if the guidance 1 and 2 fit the requiarement individually. note that while the statement check it also print out te relut of the input

  

### Experiment 2: Logical Operators to Determine Campus WiFi Access

  

```java

  

import java.util.Scanner;

  

public class LogicalOperatorWifi02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        boolean isStudent;

        boolean isLecturer;

        boolean isBlocked;

  

        System.out.print("Is the user a student? (true/false): ");

        isStudent = sc.nextBoolean();

        System.out.print("Is the user a lecturer? (true/false): ");

        isLecturer = sc.nextBoolean();

        System.out.print("Is the account currently blocked? (true/false): ");

        isBlocked = sc.nextBoolean();

  

        if ((isStudent || isLecturer) && !isBlocked) {

        System.out.println("WiFi access granted");

        } else {

        System.out.println("WiFi access denied");

        }

  

    }

}

  

```

  

1. Explain the function of the ||, &&, and ! operators in the condition above.

2. Why can a lecturer still get access when isStudent = false?

3. Change || to &&. Run the program again using test data 1 and 2. What happens, and why?

4. In the expression isStudent || isLecturer, when does isLecturer not need to be evaluated? Explain using short-circuit evaluation.

5. In the expression (isStudent || isLecturer) && !isBlocked, when does !isBlocked not need to be evaluated? Explain.

  

### Answer experiment 2

  

1. the use of the ||,&&, and ! operators is used for OR, AND,and NOT it check if the one accesing is student or lecturer check if the account is not blocked.

2. becouse it use the OR and or only take one thing that is true to make everything count as truu in that statement.

3. acces will be denied as both lecturer ans student need to be true.

4. true || fale = true

5. when the input is false

  

### Experiment 3: Nested IF and Logical Operators to Determine Laboratory Access

  

```java

  

import java.util.Scanner;

public class NestedLabAccess02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        boolean isActiveStudent;

        boolean isSanctioned;

        boolean hasLecturerPermit;

        boolean isLabAssistant;

  

        System.out.println("is active student? (true/false)");

        isActiveStudent = sc.nextBoolean();

        System.out.println("is sanction? (true/false)");

        isSanctioned = sc.nextBoolean();

        System.out.println("has lecture permit? (true/false)");

        hasLecturerPermit = sc.nextBoolean();

        System.out.println("is lab assisst? (true/false)");

        isLabAssistant = sc.nextBoolean();

        if (isActiveStudent && !isSanctioned) {

            if (hasLecturerPermit || isLabAssistant) {

            System.out.println("Laboratory access granted");

            } else {

            System.out.println("Access denied: lecturer permission or lab assistant status required");

            }

        } else {

        System.out.println("Access denied: student status does not meet the requirement");

        }

  

    }

}

  

```

  

1. Why is the check hasLecturerPermit || isLabAssistant placed inside the first IF?

2. Explain the function of the &&, ||, and ! operators in this program.

3. Can the access requirement be written as a single condition: isActiveStudent && !isSanctioned && (hasLecturerPermit || isLabAssistant)? Explain whether the final access decision stays the same.

4. What is the advantage of using Nested IF in this case, compared to a single IF, if the system needs to show different reasons for denial?

5. Create one input combination that causes access to be denied at the first level, and one that causes it to be denied at the second level.

  

### Answer experiment 3

  

1. so it can print out having acces if you are active student or are not in sanction.

2. && to check if you are active studdent and are not in sanction, || to check if you have permit to get in, and ! is to make the not in sanction.

3. its stay the same

4. the precisison and easy to read.

5. false, false, true, true. the second true, false, false, false.

  

## Assignment

  

assignment 1

  

```java

import java.util.Scanner;

public class assignment1NestedIf02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String day;

        String book;

        int buy;

        double discount = 0;

        double adddiscount;

            System.out.println("what day is today?");

            day = sc.nextLine().trim();

            if (day.equalsIgnoreCase("wednesday")) {

                System.out.println("what book do you want to buy?");

                book = sc.nextLine().trim();

                System.out.println("how many " + book + " do you want to buy?");

                buy = Integer.parseInt(sc.nextLine().trim());

                if (book.equalsIgnoreCase("dictionary")) {

                    discount = 0.1;

                    if (buy > 2) {

                        adddiscount = 0.02 * buy;

                    } else {

                        adddiscount = 0;

                    }

                } else if (book.equalsIgnoreCase("novel")) {

                    discount=0.07;

                    if (buy > 3){

                        adddiscount = 0.02*buy;

                    } else{

                        adddiscount=0;

                    }

                } else{

                    if (buy > 3) {

                        discount=0;

                        adddiscount=0.05*buy;

                    } else {

                        adddiscount=0;

                    }  

                }

                double totaldiscount = adddiscount + discount;

                System.out.println("discount is "+ totaldiscount);

            } else {

  

            }

    }

}

```

  

Assignmnet 2

  

```java

import java.util.Scanner;

public class assgnment2Nestedif02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        boolean status;

        boolean sanction;

        boolean certificate;

        int basic;

        int interview;

        System.out.println("input student status active or not(true/false): ");

        status= sc.nextBoolean();

        System.out.println("input is studdent is sanction (true/false): ");

        sanction = sc.nextBoolean();

  

        if (status==true && !sanction){

             System.out.println("has a certificate(true/false): ");

            certificate = sc.nextBoolean();

            System.out.println("basic programming grade: ");

            basic= sc.nextInt();

            if(basic>=80 || certificate == true){

                 System.out.println("go interview and put interview grade: ");

                interview=sc.nextInt();

                if(interview>=75){

                    System.out.println("succses");

                } else {System.out.println("failled the interview");}

            } else{System.out.println("minimum grade is 80");}

        }else if(status==false&&!sanction){System.out.println("you are in sanction");

        } else {System.out.println("you are not active");}

    }

}

  

```