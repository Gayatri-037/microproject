# Matrix Addition Using Java

## 1. Project Description

This project demonstrates the addition of two 2×2 matrices using Java.
It uses classes, objects, methods, two-dimensional arrays, and returning
objects.

## 2. Concepts Used

-   Classes and Objects
-   Two-dimensional (2-D) Arrays
-   Methods with Objects as Parameters
-   Returning Objects
-   Matrix Addition
-   Scanner Class for User Input

## 3. Program Working

1.  Create two `Matrix` objects.
2.  Read elements of the first matrix.
3.  Read elements of the second matrix.
4.  Add both matrices using the `add()` method.
5.  Return the resultant matrix object.
6.  Display both input matrices and the resultant matrix.

## 4. Source Code

``` java
import java.util.Scanner;

class Matrix {
    int a[][] = new int[2][2];

    // Read matrix elements
    void getMatrix(Scanner sc) {
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                a[i][j] = sc.nextInt();
            }
        }
    }

    // Add two matrices
    Matrix add(Matrix obj) {
        Matrix result = new Matrix();

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                result.a[i][j] = a[i][j] + obj.a[i][j];
            }
        }

        return result;
    }

    // Display matrix
    void display() {
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                System.out.print(a[i][j] + " ");
            }
            System.out.println();
        }
    }
}

public class Main {
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);

        Matrix m1 = new Matrix();
        Matrix m2 = new Matrix();

        System.out.println("Enter first matrix:");
        m1.getMatrix(sc);

        System.out.println("Enter second matrix:");
        m2.getMatrix(sc);

        Matrix m3 = m1.add(m2);

        System.out.println("First Matrix:");
        m1.display();

        System.out.println("Second Matrix:");
        m2.display();

        System.out.println("Addition of Matrices:");
        m3.display();

        sc.close();
    }
}
```

## 5. Sample Input

``` text
Enter first matrix:
1 2
3 4

Enter second matrix:
4 5
6 7
```

## 6. Output

``` text
First Matrix:
1 2
3 4

Second Matrix:
4 5
6 7

Addition of Matrices:
5 7
9 11
```

## 7. Formula

Each element of the resultant matrix is calculated as:

\[ C\[i\]\[j\] = A\[i\]\[j\] + B\[i\]\[j\] \]

## 8. Conclusion

This program successfully performs the addition of two 2×2 matrices
using Java. It helps understand object passing, returning objects, and
two-dimensional arrays.
