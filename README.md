# Tema-3-Desenvolvendo-a-L-gica-do-Jogo
Logica do Jogo
#include <stdio.h>
#include <stdlib.h>

// Estrutura da carta
typedef struct {
    char nome[50];
    long populacao;
    double area;
    double pib;
    double densidade;
} Carta;

// Função para exibir o menu de atributos dinamicamente
void exibirMenu(int atributoBloqueado) {
    printf("\nEscolha um atributo:\n");

    if (atributoBloqueado != 1)
        printf("1 - Populacao\n");
    if (atributoBloqueado != 2)
        printf("2 - Area\n");
    if (atributoBloqueado != 3)
        printf("3 - PIB\n");
    if (atributoBloqueado != 4)
        printf("4 - Densidade Demografica\n");

    printf("Opcao: ");
}

// Função para obter o valor do atributo escolhido
double obterValor(Carta c, int atributo) {
    switch (atributo) {
        case 1: return c.populacao;
        case 2: return c.area;
        case 3: return c.pib;
        case 4: return c.densidade;
        default: return 0;
    }
}

// Função para obter o nome do atributo
const char* nomeAtributo(int atributo) {
    switch (atributo) {
        case 1: return "Populacao";
        case 2: return "Area";
        case 3: return "PIB";
        case 4: return "Densidade Demografica";
        default: return "Desconhecido";
    }
}

int main() {
    // Cartas pré-cadastradas
    Carta carta1 = {"Brasil", 203000000, 8515767.0, 2100.0, 23.8};
    Carta carta2 = {"Canada", 38000000, 9984670.0, 2100.0, 4.0};

    int atributo1 = 0, atributo2 = 0;

    printf("=== COMPARACAO DE CARTAS ===\n");
    printf("Cartas em jogo:\n");
    printf("1 - %s\n", carta1.nome);
    printf("2 - %s\n", carta2.nome);

    // Escolha do primeiro atributo
    do {
        exibirMenu(0);
        scanf("%d", &atributo1);

        if (atributo1 < 1 || atributo1 > 4) {
            printf("Opcao invalida! Tente novamente.\n");
        }
    } while (atributo1 < 1 || atributo1 > 4);

    // Escolha do segundo atributo (menu dinâmico)
    do {
        exibirMenu(atributo1);
        scanf("%d", &atributo2);

        if (atributo2 < 1 || atributo2 > 4 || atributo2 == atributo1) {
            printf("Opcao invalida! Escolha um atributo diferente.\n");
        }
    } while (atributo2 < 1 || atributo2 > 4 || atributo2 == atributo1);

    // Obtenção dos valores
    double v1_a1 = obterValor(carta1, atributo1);
    double v2_a1 = obterValor(carta2, atributo1);
    double v1_a2 = obterValor(carta1, atributo2);
    double v2_a2 = obterValor(carta2, atributo2);

    // Soma dos atributos
    double soma1 = v1_a1 + v1_a2;
    double soma2 = v2_a1 + v2_a2;

    // Exibição clara do resultado
    printf("\n=== RESULTADO DA COMPARACAO ===\n");
    printf("Pais 1: %s\n", carta1.nome);
    printf("Pais 2: %s\n\n", carta2.nome);

    printf("Atributos escolhidos:\n");
    printf("- %s\n", nomeAtributo(atributo1));
    printf("- %s\n\n", nomeAtributo(atributo2));

    printf("%s:\n", carta1.nome);
    printf("  %s: %.2f\n", nomeAtributo(atributo1), v1_a1);
    printf("  %s: %.2f\n", nomeAtributo(atributo2), v1_a2);
    printf("  Soma: %.2f\n\n", soma1);

    printf("%s:\n", carta2.nome);
    printf("  %s: %.2f\n", nomeAtributo(atributo1), v2_a1);
    printf("  %s: %.2f\n", nomeAtributo(atributo2), v2_a2);
    printf("  Soma: %.2f\n\n", soma2);

    // Resultado final
    if (soma1 > soma2) {
        printf("Vencedor: %s\n", carta1.nome);
    } else if (soma2 > soma1) {
        printf("Vencedor: %s\n", carta2.nome);
    } else {
        printf("Empate!\n");
    }

    return 0;
}
