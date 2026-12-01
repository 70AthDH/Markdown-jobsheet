# Jobsheet 7: Case Study: Selection Structures with Git and GitHub

  

## Objective

  

* Solve case studies using basic and nested selection structures.

* Save and submit work using Git and GitHub through Visual Studio Code.

* Collaborate with classmates using GitHub repositories.

  

---

  

### Practicum

  

#### Initial Setup & Experiment 1

  

1. **Git Identity Setup**: Git global parameters were configured using the terminal with the following commands:

   ```bash

   git config --global user.name "user-name"

   git config --global user.email "user-email"

   ```

2. **Repository Creation**: Created a public repository named `PraktikumDaspro02` on GitHub without an initial README file, cloned it locally via VS Code, created `README.md`, staged the changes, and published the branch to GitHub.

  

---

  

#### Experiment 2: Case Study 1 — Basic Selection

  

1. **Flowchart Implementation**: The program calculates the total price for coffee purchases, applies a 10% discount if the total exceeds or equals Rp100,000, and verifies whether the provided payment is sufficient to calculate change or report a deficit.

2. **Source Code (`StudiKasus102.java`)**:

  

```java

import java.util.Scanner;

public class casestudy02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int price_cup = 18000;

        int cup_amount, pay, discount, total_pay;

        int money_return, money_less;

        System.out.println("how many cup do you want to buy\t: ");

        cup_amount = Integer.parseInt(sc.nextLine().trim());

        System.out.println("pay up\t: ");

        pay = Integer.parseInt(sc.nextLine().trim());

        int total_price;

        total_price = cup_amount * price_cup;

        discount = 0;

        if (total_price >= 100000){

            discount = total_price * 10 / 100;

        }

        total_pay = total_price - discount;

        System.out.println("the total price is\t: " + total_price);

        System.out.println("the total discount is\t: " + discount);

        System.out.println("the total pay is\t: "+ total_pay);

        if (pay>=total_pay){

            money_return = pay - total_pay;

            System.out.println("money return\t: "+money_return);

        } else{

            money_less = total_pay-pay;

            System.out.println("not enough money, need\t: "+money_less);

        }

        sc.close();

    }

}

```

  

3. **Git Commit Log**:

   * Commit 1: `SK1: input and variable declaration`

   * Commit 2: `SK1: discount and change logic`

  

---

  

#### Experiment 3: Case Study 2 — Nested Selection

  

1. **Selection Logic Analysis**: The decision tree uses nested `if-else` structures (maximum 3 levels deep) to evaluate student award eligibility. It first checks document completeness ($\text{documents} = 4$). If documents are complete, it checks the activity type (`BELMAWA`/`BAKORMA`/`MANDIRI` vs `PKM` vs `LAINNYA`), followed by specific criteria (competition rank $1-3$ or PKM funding status $1$).

2. **Source Code (`StudiKasus202.java`)**:

  

```java

import java.util.Scanner;

public class casestudy2_02 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String name;

        String activity;

        int doc_up;

        int com_rank;

        int pkm_fund;

        int max_doc = 4;

        int doc_need;

        System.out.println("input name\t: ");

        name =sc.nextLine().toUpperCase().trim();

        System.out.println("input activity (BELMAWA/BAKORMA/Mandiri/PKM/OTHER)\t: ");

        activity=sc.nextLine().toUpperCase().trim();

        if (null == activity){

            System.out.println("sorry you cannot get the fund");

        } else switch (activity) {

            case "BELMAWA":

            case "BAKORMA":

            case "MANDIRI":

                System.out.println("rank\t: ");

                com_rank = sc.nextInt();

                if (com_rank > 0 && com_rank <= 3){

                    System.out.println("how many document uploaded\t: ");

                    doc_up=sc.nextInt();

                    if (doc_up == max_doc){

                        System.out.println("document complete");

                    } else if (doc_up < max_doc){

                        doc_need = max_doc - doc_up;

                        System.out.println("document need "+doc_need);

                    } else {}

                } else{

                    System.out.println("sorry but you cannotget the fund");

                }   break;

            case "PKM":

                System.out.println("are you approved? (1/0)\t: ");

                pkm_fund = sc.nextInt();

                if (pkm_fund == 1){

                    System.out.println("how many document uploaded\t: ");

                    doc_up=sc.nextInt();

                    if (doc_up == max_doc){

                        System.out.println("document complete");

                    } else if (doc_up < max_doc){

                        doc_need = max_doc - doc_up;

                        System.out.println("document need "+doc_need);

                    }

                } else {

                    System.out.println("you are not approved");

                }   break;

            default:

                System.out.println("sorry you cannot get the fund");

                break;

        }

    }

}

```

  

3. **Git Commit Log**:

   * Commit 1: `SK2: competition branch`

   * Commit 2: `SK2: PKM and other branches`

  

---

  

#### Experiment 4: Cross-Testing Results

  

The repository was shared with classmate collaborator for cross-testing execution.

  

### Test Results for Case Study 2 by Rizqi Ainul Yakin

  

Hasil Uji Studi Kasus 2 oleh Farhan Rizqi Ainul Yakin

| No | Jenis | Dokumen | Juara/Dana | Output | Sesuai? |

|----|-------|---------|------------|---------|---------|

| 1 | BAKORMA | 3 | 1 | document need 1 | Ya |

| 2 | MANDIRI | 4 | 0 | sorry but you cannot get the fund | Ya |

| 3 | PKM | 4 | 1 | document complete | Ya |

| 4 | Lainnya | 4 | null | sorry but you cannot get the fund | Ya |

  

---

  

## repo

[jobsheet-repo](https://github.com/70AthDH/praktikumdaspro02)