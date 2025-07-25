```java
package divideyvenceras;
import java.util.Random;
import java.util.Scanner;
import java.util.Arrays;

public class DivideYVenceras  {

    public static void main(String[] args) {
        int[] array = {34, 12, 5, 66, 1, 89, 23};

        System.out.println("Original: " + Arrays.toString(array));
        mergeSort(array, 0, array.length - 1);
        System.out.println("Ordenado: " + Arrays.toString(array));
    }

    public static void mergeSort(int[] arr, int izq, int der) {
        if (izq < der) {
            int mid = (izq + der) / 2;
            mergeSort(arr, izq, mid);
            mergeSort(arr, mid + 1, der);
            merge(arr, izq, mid, der);
        }
    }

    public static void merge(int[] arr, int izq, int mid, int der) {
        int n1 = mid - izq + 1;
        int n2 = der - mid;

        int[] L = new int[n1];
        int[] R = new int[n2];

        for (int i = 0; i < n1; i++) L[i] = arr[izq + i];
        for (int j = 0; j < n2; j++) R[j] = arr[mid + 1 + j];

        int i = 0, j = 0, k = izq;
        while (i < n1 && j < n2) {
            arr[k++] = (L[i] <= R[j]) ? L[i++] : R[j++];
        }

        while (i < n1) arr[k++] = L[i++];
        while (j < n2) arr[k++] = R[j++];
    }
}

```

![Divide y vencerás](https://raw.githubusercontent.com/andres726127/An-lisis-de-Algoritmos/refs/heads/main/carpeta_nueva/divideYvenceras.png)