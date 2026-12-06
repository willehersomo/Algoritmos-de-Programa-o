# Algoritmos de Programação

Exercícios em **C** feitos para as disciplinas de **Algoritmos de Programação 1 (ALP1)** e **Algoritmos de Programação 2 (ALP2)** na graduação. Cada lista tem o enunciado em PDF e as resoluções em arquivos `.c`.

## ALP1

| Lista | Tema | Exercícios |
|-------|------|------------|
| [Lista 1](ALP1/Lista%201) | Estrutura sequencial | 12 |
| [Lista 2](ALP1/Lista%202) | Estrutura sequencial (continuação) | 8 |
| [Lista 3](ALP1/Lista%203) | Estruturas de decisão (`if`/`else`, `switch`) | 17 |
| [Lista 4](ALP1/Lista%204) | Estruturas de repetição (`for`, `while`) | 13 |

## ALP2

| Lista | Tema | Conteúdo |
|-------|------|----------|
| [Lista 1: Funções](ALP2/Lista%201%20-%20Fun%C3%A7%C3%B5es) | Funções e vetores | exercícios próprios (cadastro de alunos, e-mail, manipulação de vetores, supermercado, vetores paralelos) e as resoluções postadas pela professora na correção |
| [Lista 2: Matriz e String](ALP2/Lista%202%20-%20Matriz%20e%20String) | Matrizes e strings | exercícios de matrizes e de manipulação de strings |
| [Lista 3: Registros e Tabela](ALP2/Lista%203%20-%20Registros%20e%20Tabela) | `struct` | sistema de produtos e vendas dividido em módulos (`produtos.h`, `vendas.h`, `auxiliar.h`) |
| [Lista 4: Arquivos Texto](ALP2/Lista%204%20-%20Arquivos%20Texto) | Arquivos texto | partes 1 e 2: leitura e escrita de arquivos texto, incluindo a geração de arquivos HTML e CSS e cadastros de disciplinas e produtos |
| [Lista 5: Projeto](ALP2/Lista%205%20-%20Projeto) | Projeto final | sistema de controle de empréstimos de uma biblioteca |

O arquivo [`ALP2/Comentários com relação as atividades.pdf`](ALP2/Coment%C3%A1rios%20com%20rela%C3%A7%C3%A3o%20as%20atividades.pdf) traz o retorno sobre as atividades.

### Projeto: controle de empréstimos da biblioteca

Arquivos: `principal_binario.c`, `aluno.h`, `livro.h` e `emprestimo.h`. O enunciado está em `Projeto 1 - Controle de Emprestimos.pdf`.

Sistema com menu para:
1. cadastrar alunos;
2. cadastrar livros;
3. listar os alunos;
4. ver a situação de um livro;
5. registrar um novo empréstimo;
6. listar os empréstimos de um aluno;
7. ver a quantidade de empréstimos de um curso;
8. listar os livros disponíveis;
9. listar os livros com atraso;
10. registrar uma devolução;
11. ver o total de empréstimos de cada livro.

## Como compilar e executar

Cada exercício é um programa independente:

```bash
gcc "ALP1/Lista 3/Ex1.c" -o ex1
./ex1
```

Nos projetos divididos em módulos, compile o `.c` principal estando na pasta dele, para que os `.h` sejam encontrados:

```bash
cd "ALP2/Lista 5 - Projeto/Projeto"
gcc principal_binario.c -o biblioteca
./biblioteca
```
