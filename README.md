# Super_Trunfo.c

#include <stdio.h>
// Criando as Cartas do Super Trunfo
int main() {
    // Declarando as variáveis com nomes válidos
    int o_numero_de_pontos_turisticos;
    float população;
    float area_km2;
    float PIB;
    //Escolha um Estado e  uma cidade 
    // Defina um codigo de carta EX:(A01)
    char estado [50];
    char cidade [50];
    char codigo_da_carta [20];
    // Descrição das informações
    
    printf("Digite o nome do estado: ");
    scanf("%s", estado ); 
    
    printf("Digite o nome da cidade:");
      scanf("%s", cidade );
      
      printf("Digite o codigo da carta :");
      scanf("%s", codigo_da_carta);
      
      printf("Digite a população (apenas numeros):");
      scanf("%d", população);
      
      printf("Digite a area km2 (use apenas numeros)");
      scanf("%f",area_km2);
      
      // O Codigo so vai ate aqui
      // essa a parte abaixo nao aparece na execução
      // Não sei como fazer aparecer 
      
      printf("Digite o numero de pontos turisticos");
      scanf("%d",&o_numero_de_pontos_turisticos);
      
      printf("Digite o PIB ");//use apenas numeros
      scanf("%d", &PIB);
      
      
    return 0;
    }
