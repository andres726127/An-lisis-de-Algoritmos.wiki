```Java
package pseudoaleatorios;
import java.util.Scanner;

public class Pseudoaleatorios {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Cantidad de números a generar: ");
        int cantidad = scanner.nextInt();

        System.out.print("Ingrese la semilla (X0): ");
        long x = scanner.nextLong();

        // Parámetros clásicos para el algoritmo
        final long a = 1664525;     // multiplicador
        final long c = 1013904223;  // incremento
        final long m = (long) Math.pow(2, 32);  // módulo

        System.out.println("Números pseudoaleatorios generados:");
        for (int i = 0; i < cantidad; i++) {
            x = (a * x + c) % m;
            System.out.println(x);
        }

        scanner.close();
    }
}

```
![Imagen de la ejecución](https://raw.githubusercontent.com/andres726127/An-lisis-de-Algoritmos/refs/heads/main/carpeta_nueva/Pseudonumeros.png)

