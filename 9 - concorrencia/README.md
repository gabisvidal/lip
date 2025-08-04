
# C - Gerenciamento Manual:

``` c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Aloca memória manualmente
    int *numeros = malloc(5 * sizeof(int));
    if (numeros == NULL) {
        printf("Erro: sem memória disponível!\n");
        return 1;
    }
    
    // Usa a memória
    for (int i = 0; i < 5; i++) {
        numeros[i] = i * 10;
        printf("Valor %d na posição %d\n", numeros[i], i);
    }
    
    // OBRIGATÓRIO: libera a memória
    free(numeros);
    numeros = NULL; // Boa prática: evita ponteiro pendurado
    return 0;
}

```
# Java - Garbage Collector Automático:

``` java
public class GerenciamentoMemoria {
    public static void main(String[] args) {
        // Cria objetos sem se preocupar com limpeza
        for (int i = 0; i < 1000; i++) {
            String texto = "Objeto número " + i;
            System.out.println(texto);
            // GC limpa automaticamente quando necessário
        }
        
        // Array grande - GC cuida da limpeza
        int[] numerosGrandes = new int[1000000];
        for (int i = 0; i < numerosGrandes.length; i++) {
            numerosGrandes[i] = i;
        }
        
        System.gc(); // Sugere limpeza (GC decide se faz ou não)
    }
}
```