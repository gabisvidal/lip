## Exemplo CasaLang:

``` c
temperatura_ideal = 23;
hora_atual = 7;
ligar(luz, "quarto");
ligar(arcondicionado, temperatura_ideal);
se (hora_atual >= 7) {
    ligar(cafeteira);
    ligar(tv, "canal_noticias");
} senao {
    esperar(30);
}
 
### Passagem por VALOR:

``` c

void tentar_alterar(int copia) {
    copia = 999; // Só muda a cópia!
    printf("Na função: %d\n", copia); // Mostra 999
}

int main() {
    int original = 42;
    tentar_alterar(original);
    printf("Original: %d\n", original); // Ainda é 42!
}
 Passagem por REFERÊNCIA:
void alterar_original(int *endereco) {
    *endereco = 999; // Vai no endereço e muda o original!
}

int main() {
    int original = 42;
    alterar_original(&original); // Passa o endereço
    printf("Original agora: %d\n", original); // Virou 999!
}

