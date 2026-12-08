# 📋 Sistema de Clientes em C

Projeto desenvolvido em **linguagem C** como parte dos estudos iniciais de programação na faculdade.

O projeto consiste em um sistema simples de gerenciamento de clientes, executado pelo terminal, permitindo cadastrar, listar, buscar e excluir clientes.

## 🎯 Objetivo

O principal objetivo do projeto é praticar conceitos básicos da linguagem C, como:

* Estruturas (`struct`)
* Vetores
* Strings
* Estruturas de repetição
* Estruturas condicionais
* Funções de entrada e saída
* Manipulação de strings
* Organização de dados
* Lógica de programação

## ⚙️ Funcionalidades

O sistema possui um menu com as seguintes opções:

### 1. Cadastrar cliente

Permite cadastrar um novo cliente informando:

* Nome
* Telefone

Cada cliente recebe automaticamente um ID.

### 2. Listar clientes

Exibe todos os clientes cadastrados no sistema, mostrando:

* ID
* Nome
* Telefone

### 3. Buscar cliente

Permite procurar um cliente através do nome informado.

### 4. Excluir cliente

Permite excluir um cliente utilizando seu ID.

Após a exclusão, os clientes restantes são reorganizados e os IDs são atualizados.

### 5. Sair

Encerra a execução do sistema.

## 🧠 Conceitos utilizados

O projeto utiliza uma `struct` para armazenar as informações de cada cliente:

```c
struct Cliente {
    int id;
    char nome[50];
    char telefone[20];
};
```

Os clientes são armazenados em um vetor com capacidade máxima de **100 registros**:

```c
#define MAX 100
struct Cliente clientes[MAX];
```

Também são utilizadas funções da biblioteca `string.h`, como:

* `strcmp()` — comparação de strings
* `strcspn()` — utilizada para remover o `\n` capturado pelo `fgets()`

## 💻 Como executar

### Pré-requisitos

É necessário possuir um compilador C instalado, como o **GCC**.

### Compilando

No terminal, dentro da pasta do projeto, execute:

```bash
gcc main.c -o sistema_clientes
```

### Executando

No Windows:

```bash
sistema_clientes.exe
```

No Linux/macOS:

```bash
./sistema_clientes
```

## 📁 Estrutura do projeto

```text
sistema-clientes-c/
│
├── main.c
└── README.md
```

## 🖥️ Exemplo de funcionamento

```text
===== SISTEMA DE CLIENTES =====
1 - Cadastrar cliente
2 - Listar clientes
3 - Buscar cliente
4 - Excluir cliente
5 - Sair
Escolha uma opcao:
```

Ao cadastrar um cliente:

```text
Nome: Rodrigo
Telefone: 99999-9999

Cliente cadastrado com sucesso!
```

## 🚀 Possíveis melhorias

Como este é um projeto inicial, existem várias funcionalidades que podem ser adicionadas futuramente, por exemplo:

* Editar dados de um cliente
* Buscar por telefone
* Salvar os clientes em um arquivo
* Carregar os dados ao iniciar o programa
* Utilizar funções para organizar melhor o código
* Melhorar a validação das entradas
* Criar uma interface mais completa

## 📚 Sobre o projeto

Este projeto foi desenvolvido com o objetivo de colocar em prática os primeiros conhecimentos adquiridos em **programação em C**, servindo também como um dos meus primeiros projetos para estudo e utilização do Git/GitHub.

**Primeiro projeto em C desenvolvido durante a faculdade.** 🎓

---

### 👨‍💻 Autor

**Rodrigo Alves de Carvalho Souza**

Projeto acadêmico desenvolvido para fins de estudo.
