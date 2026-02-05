# 🧩 Jogo de Sudoku em Java

Projeto simples de **Sudoku em Java**, criado com o objetivo de **praticar e demonstrar habilidades básicas na linguagem Java**.

---

## 📌 Sobre o Projeto

Este projeto implementa um **Sudoku 9x9 jogado pelo console**. O tabuleiro inicial é carregado por meio de **argumentos da linha de comando (`args`)**.

Cada posição do tabuleiro é definida no seguinte formato:

```
coluna,linha;numero,fixo
```

### Exemplo

```
0,0;9,false
```

Significado:

* **coluna**: posição da coluna (0 a 8)
* **linha**: posição da linha (0 a 8)
* **numero**: valor da célula (0 a 9, onde 0 significa vazio)
* **fixo**: indica se o número é fixo (`true`) ou editável (`false`)

---

## 🚀 Funcionalidades

* Jogo de Sudoku no console
* Tabuleiro inicial carregado via `args`
* Células fixas e não fixas
* Organização usando Programação Orientada a Objetos
* Validação básica de dados

---

## 🛠️ Tecnologias Utilizadas

* **Java**
* Bibliotecas padrão do Java

---

## ▶️ Como Executar o Projeto

### 1. Compilar

```bash
javac Main.java
```

### 2. Executar com argumentos

```bash
java Main 0,0;5,true 1,0;3,true 2,0;0,false ...
```

⚠️ O jogo espera **81 argumentos**, um para cada posição do Sudoku.

---

## 👤 Autor

Desenvolvido por **Anderson Dantas Bernardo**
Estudante de Java ☕

---
