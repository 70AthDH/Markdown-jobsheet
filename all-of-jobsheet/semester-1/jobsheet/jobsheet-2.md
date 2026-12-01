# BASIC PROGRAMING PRACTICUM REPORT

## JOB SHEET 2 : BASIC PROGRAMING LANGUAGE

Made by:

Name: Athaaullah Dhiyaaul Haq

NIM: 264107020187

Class: TI - 1I

State Polytechnic of MALANG, Department of Information Technology

Bachelor of Applied Science in Informatics Engineering

---

## Experiment list

- [Experiment 1: Use of Variable](https://claude.ai/chat/7038b701-f7bb-4252-bef4-06f91ad5bf1d#experiment-1)
- [Experiment 2: Use of Data Type](https://claude.ai/chat/7038b701-f7bb-4252-bef4-06f91ad5bf1d#experiment-2)
- [Experiment 3: Use of Operators](https://claude.ai/chat/7038b701-f7bb-4252-bef4-06f91ad5bf1d#experiment-3)
- [Experiment 4: Case Study](https://claude.ai/chat/7038b701-f7bb-4252-bef4-06f91ad5bf1d#experiment-4)
- [Assignment: Case Study](https://claude.ai/chat/7038b701-f7bb-4252-bef4-06f91ad5bf1d#assignment)

---

## practicum

### Experiment 1

Question

1. Change the variable name so that the variable naming model is good and correct!
2. What is the function of %s in the statement below? Is there anything you can use instead of %s? Name and explain it!

Answer

1. By doing that I can read it perfectly without confusion, but it also taught me that using $ and _ is valid in a name.
2. The use of it is to be a place holder for string.format and you can use for decimal f for double b for boolean and c for char.

### Experiment 2

Question

1. Explain why the bloodGroup does not display an "A"!
2. Explain the meaning of byte distance = (byte) 130! Then, explain why the results change when displayed!
3. In the syntax float temperature = 60.50F; remove the letter F, then run again. What happened?
4. Why does the result change when displaying weight values?
5. Explain the meaning of initializing 0x10 on number variables! What does it do?

Answer

1. The function of the command javac is used to compile the java source code into a bytecode, bytecode is a low level language that java virtual machine (JVM) runs. If the code you write have no errors it will make a new file with .class.
2. Byte only have 127 at max and -128 at minimum. If it reach more than 127 it becomes overflow and loop back to -128 and move up, as the result of this experiment is -126.
3. When you run it without the f it becomes double automatically and cant run the code as the code variable if written as float.
4. Because float use half the memory of double so it store only store half the information and it also automatically round out the last number digit.
5. It is hexadecimal that use 16 unique character form 0 to 9 and A to F.

### Experiment 3

Question

1. Explain, in your opinion, the difference between a + b * c and (a + b) * c
2. What is the difference between a / b and a % b?

Answer

1. The different is that a + b * c do the b * c first then add a, as when (a + b) * c it does the a + b then do * c.
2. / is for divide while % is for modulo.

### Experiment 4

Question

1. Explain why you have to declare Scanner in Experiment 4?
2. Explain the use of the program snippets below!

```java
base=sc.nextint();
height=sc,nextint();
```

Answer

1. So user can put an input to the code without changing the variable.
2. It is use to put input of the variable as an integer so the variable now have a value.

---

## Assignment

### Case Study

Case study answer for 1&2

Code 1:

```java
public class aj2s1 {
    public static void main(String[] args) {
        int gaji = 3000000;
        double iuran = 0.05 ;
        int tunjangan = 150000;
        int anak = 3;

        double bersih = gaji - (gaji * iuran);
        double totalTunjangan = tunjangan * anak;
        double totalGaji = bersih + totalTunjangan;
        System.out.println("Gmonthly salary: " + totalGaji);

    }

}
```

Code 2:

```java
import java.util.Scanner;

public class aj2s1 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int gaji;
        double iuran = 0.05 ;
        int tunjangan;
        int anak;

        System.out.print("Input your monthly salary: ");
        gaji = sc.nextInt();
        System.out.print("Input your children monthly allowance: ");
        tunjangan = sc.nextInt();
        System.out.print("Input the number of children: ");
        anak = sc.nextInt();
        double bersih = gaji - (gaji * iuran);
        double totalTunjangan = tunjangan * anak;
        double totalGaji = bersih + totalTunjangan;
        System.out.println("Gmonthly salary: " + totalGaji);


        sc.close();
    }

}
```

Case study answer for 3&4

Code 3:

```java
public class aj2s1a2 {
    public static void main(String[] args) {
        double widht = 50.0;
        double height = 100.0;
        double cdiameter = 2;
        double circle = cdiameter * 3.14;
        double swidht = 2, slenght = 2;
        double square = swidht * slenght;
        double area = widht * height;
        System.out.println("Area of land = " + area);
        double pond = circle;
        System.out.println("Area of pond = " + pond);
        double spond = square;
        System.out.println("Area of square pond = " + spond);
        double land = area - pond - spond;
        System.out.println("Area of land excluding ponds = " + land);
    }

}
```

Code 4:

```java
import java.util.Scanner;

public class aj2s1a2 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double widht;
        double height;
        double cdiameter;
        double swidht, slenght;

        System.out.print("Input the width of land: ");
        widht = sc.nextDouble();
        System.out.print("Input the height of land: ");
        height = sc.nextDouble();
        System.out.print("Input the diameter of pond: ");
        cdiameter = sc.nextDouble();
        System.out.print("Input the width of square pond: ");
        swidht = sc.nextDouble();
        System.out.print("Input the length of square pond: ");
        slenght = sc.nextDouble();
        double circle = cdiameter * 3.14;
        double square = swidht * slenght;
        double area = widht * height;

        System.out.println("Area of land = " + area);
        double pond = circle;
        System.out.println("Area of pond = " + pond);
        double spond = square;
        System.out.println("Area of square pond = " + spond);
        double land = area - pond - spond;
        System.out.println("Area of land excluding ponds = " + land);
    }

}
```