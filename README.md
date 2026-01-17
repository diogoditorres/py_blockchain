# ⛓️ Py_Blockchain

![Project Status](https://img.shields.io/badge/status-concluído-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Python Version](https://img.shields.io/badge/python-3.x-blueviolet)

Uma implementação funcional de uma Blockchain criada do zero em **Python**, com uma interface web amigável desenvolvida em **Flask**.

Este projeto foi desenvolvido para entender na prática os conceitos fundamentais da descentralização: Hash, Proof of Work (Mineração) e Imutabilidade.

---

## 📸 Screenshots

### 1. Estado Inicial
Ao iniciar o sistema, apenas o **Bloco Gênese** existe. O servidor aguarda ações do usuário.

![Estado Inicial](screenshots/inicio.png)

<br>

### 2. Blockchain Ativa
Após realizar transações e clicar em minerar, novos blocos são validados pelo Proof of Work e adicionados à corrente (Ledger).

![Blockchain Minerada](screenshots/minerado.png)

---

## 🚀 Funcionalidades

* **Mineração Real (Proof of Work):** O sistema exige esforço computacional (cálculo de hash com 4 zeros iniciais) para validar blocos.
* **Imutabilidade:** Cada bloco contém o hash do bloco anterior. Alterar um dado no passado quebra toda a corrente.
* **Carteira Automática:** O nó minerador recebe recompensas automaticamente a cada bloco forjado.
* **Interface Web Dark Mode:** Dashboard visual para interagir com a blockchain sem precisar de linhas de comando.
* **Mempool:** Transações ficam em espera até serem mineradas num bloco.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3:** Lógica de Backend e Criptografia (SHA-256).
* **Flask:** Framework Web para criar a API e servir o HTML.
* **HTML5 & CSS3:** Interface visual moderna com tema escuro.
* **Bootstrap 5:** Estilização responsiva e componentes visuais.

---

## 📦 Como rodar o projeto

### Pré-requisitos
Certifique-se de ter o **Python** instalado em sua máquina.

### Passo a Passo

1.  **Clone o repositório** (ou baixe os arquivos):
    ```bash
    git clone [https://github.com/diogoditorres/py_blockchain.git](https://github.com/diogoditorres/py_blockchain.git)
    cd py_blockchain
    ```

2.  **Crie um ambiente virtual (Opcional, mas recomendado):**
    ```bash
    # Windows
    python -m venv venv
    .\venv\Scripts\activate

    # Linux/Mac
    source venv/bin/activate
    ```

3.  **Instale as dependências:**
    ```bash
    pip install Flask requests
    ```

4.  **Execute o servidor:**
    ```bash
    python app.py
    ```

5.  **Acesse no navegador:**
    Abra `http://localhost:5000` para começar a usar

---

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, foram aplicados conceitos de:
* Estruturas de Dados (Listas encadeadas, Dicionários).
* Algoritmos de Consenso (Proof of Work).
* Criptografia e Hashing (SHA-256).
* Desenvolvimento Web Fullstack (Python + HTML/JS).

---

## 📄 Licença

Este projeto está sob a licença MIT - sinta-se à vontade para usar e modificar.

---
Desenvolvido por **[Diogo]** 