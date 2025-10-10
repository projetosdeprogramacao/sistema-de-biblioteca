# Sistema de Biblioteca 📚
// PRÁTICA: SISTEMA DE BIBLIOTECA - PARTE 1

## 🎯 Objetivo
Criar um sistema simples em C para cadastro, listagem e busca de livros, utilizando arrays estáticos e estruturas (structs).
// Implementar o cadastro e a lista de livros usando um array estático.
// foco em structs, entrada/saída de dados e organização básica.
// Implementar o cadastro e a lista de livros usando um array estático.
// foco em structs, entrada/saída de dados e organização básica.

## 🧩 Funcionalidades
- Cadastrar novo livro (nome, autor, editora, edição)  
- Listar todos os livros cadastrados  
- Buscar livro por título

  ## ⚙️ Como Compilar e Executar

```bash
gcc biblioteca.c -o biblioteca
./biblioteca

##📝 Limitações / Observações

Uso de array estático: limite fixo de livros

Sem persistência (os dados não são salvos entre execuções)

Interface de terminal (texto puro)

##🛠 Tecnologias / Ambiente

Linguagem: C

Compilador: GCC (ou outro compatível)

Testado em: Linux / macOS / (ou o que você usou)

## 🗂️ Estrutura do Projeto
#include <stdio.h>
#include <stdlib.h>//
#include <string.h> // para strcspn()

//---Constantes Globais ---
#define MAX_LIVROS 50
#define TAM_STRING 100

// ---Definição da Estrutura (struct) ---
struct Livro {
    char nome [TAM_STRING];
    char autor [TAM_STRING];
    char editora [TAM_STRING];
    int edicao;
};

//---Função para limpar o buffer de entrada ---
void limparBufferEntrada() {
    int c;
    while ((c=getchar()) != '\n' && c !=EOF);
}

// --- Função Principal (main) ---
int main () {
    struct Livro biblioteca[MAX_LIVROS];
    int totalLivros = 0;
    int opcao;

    // ---Laço Principal do Menu ---
    do {

        //Exibe o menu de opções.
        printf("===================================\n");
        printf("    BIBLIOTECA - PARTE 1\n");
        printf("===================================\n");
        printf("1 - Cadastrar Novo Livro\n");
        printf("2 - Listar Todos os Livros\n");
        printf("0 - Sair\n");
        printf("---------------------------\n");
        printf("Escolha uma opção:  ");

        //Lê a opção do usuário
        scanf("%d", &opcao);
        limparBufferEntrada(); //limpa o '\n' deixado pelo scanf.


        // ---Processamento da Opção ---
        switch (opcao) {
            case 1: // CADASTRO DE LIVRO
                printf("--- Cadastro de Novo Livro ---\n\n");

                if (totalLivros < MAX_LIVROS) {
                    printf("Digite o nome do Livro: ");
                    fgets(biblioteca[totalLivros].nome, TAM_STRING, stdin);

                    printf("Digite o Autor: ");
                    fgets(biblioteca[totalLivros].autor, TAM_STRING, stdin);

                    printf("Digite a Editora: ");
                    fgets(biblioteca[totalLivros].editora, TAM_STRING, stdin);

                    biblioteca[totalLivros].nome[strcspn(biblioteca[totalLivros].nome, "\n")] = '\0';
                    biblioteca[totalLivros].autor[strcspn(biblioteca[totalLivros].autor, "\n")] = '\0';
                    biblioteca[totalLivros].editora[strcspn(biblioteca[totalLivros].editora, "\n")] = '\0';

                    printf("Digite a Edicao: ");
                    scanf("%d", &biblioteca[totalLivros].edicao);
                    limparBufferEntrada();

                    totalLivros++;

                    printf("\nLivro cadastrado com sucesso!\n");
                } else {
                    printf("Biblioteca cheia! Não é possível cadsatar  mais Livros.\n");
                }

                printf("\nPressione Enter para Continuar...");
                getchar(); // Pausa para o usuário ler a mensagem de voltar ao menu.
                break;

                case 2: // LISTAGEM DE LIVROS
                printf("---Lista de Livros  Cadastrados---\n\n");

                if(totalLivros == 0) {
                    printf("Nenhum livro cadastrado ainda.\n");
                } else {
                    for (int i = 0; i < totalLivros; i++) {
                        printf("-----------------------------\n");
                        printf("LIVRO %d\n", i + 1);
                        printf("Nome: %s\n", biblioteca[i].nome);
                        printf("Autor: %s\n", biblioteca[i].autor);
                        printf("Editora: %s\n", biblioteca[i].editora);
                        printf("Edicao: %d\n", biblioteca[i].edicao);                     
                    }
                    printf("--------------------------------------\n");
                }
                //A pausa é crucial para que o usuário veja a lista antes 
                //do próximo loop limpar a tela. 

           

                break;

                default: //opção inválida
                    printf("\nOpcao invalida! tente novamente.\n");
                    printf("\nPressione Enter para continuar...");
                    getchar();
                    break;
                    

                }

        }while(opcao !=0);
        return 0; // Fim do programa.
    }
