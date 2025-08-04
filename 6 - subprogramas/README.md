
## Recursividade:

Exemplo fatorial que demonstra a recursividade fatorial, chamadas dentro de chamandas até atingir a condição de parada.

````c 
int fatorial(int n) {
    printf("Calculando fatorial de %d\n", n);
    if (n <= 1) {
        printf("Caso base: retornando 1\n");
        return 1;
    }
    int resultado = n * fatorial(n - 1); // Chamada recursiva
    printf("Retornando %d para fatorial(%d)\n", resultado, n);
    return resultado;
}

int main() {
    printf("Resultado: %d\n", fatorial(4)); // Calcula 4! = 24
    return 0;
}

