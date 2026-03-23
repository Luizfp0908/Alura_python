# 🍽️ Sabor Express - Sistema de Gestão de Restaurantes

O **Sabor Express** é uma aplicação de linha de comando desenvolvida em Python para gerir o cadastro e o status de funcionamento de restaurantes. O foco do projeto foi aplicar conceitos de **Estrutura de Dados**, **Tratamento de Exceções** e **Modularização**.

## 🚀 Funcionalidades

- **Cadastrar Restaurante:** Adiciona novos estabelecimentos com nome e categoria.
- **Listar Restaurantes:** Exibe de forma tabular o nome, categoria e status (Ativo/Inativo).
- **Alternar Estado:** Permite ativar ou desativar um restaurante através de uma lógica de *toggle*.
- **Tratamento de Erros:** Sistema protegido contra entradas inválidas (letras em campos numéricos) usando `try-except`.

---

## 🛠️ Tecnologias e Conceitos Aplicados

- **Python 3.12+**
- **Dicionários e Listas:** Para simular uma base de dados em memória.
- **Manipulação de Strings:** Uso de f-strings e métodos como `.ljust()` para formatação visual.
- **Controle de Fluxo:** Implementação de `match-case` (Python 3.10+) e loops `for` com condicionais.
- **Integração com o SO:** Uso da biblioteca `os` para limpeza de cache e terminal.

---

## 📂 Estrutura do Código

O código foi organizado em funções independentes para facilitar a manutenção, seguindo princípios básicos de **Clean Code**:

* `exibir_subtitulo(texto)`: Padroniza a exibição de títulos e limpa o terminal.
* `cadastrar_restaurante()`: Garante a integridade dos dicionários na lista.
* `alternar_estado_restaurante()`: Implementa a lógica de busca e alteração de estado booleano.

---

## ⚙️ Como Executar

1. Certifique-se de ter o Python instalado.
2. Clone o repositório:
   ```bash
   git clone [https://github.com/Luizfp0908/Sabor-Express.git](https://github.com/Luizfp0908/Sabor-Express.git)
