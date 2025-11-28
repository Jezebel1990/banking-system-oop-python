# 🏦​​ Sistema Bancário em Python (Orientado a Objetos)

Este projeto é uma implementação de um **sistema bancário simples**, utilizando **Python** e conceitos de **Programação Orientada a Objetos (POO)**.  
Ele permite criar clientes, criar contas, realizar depósitos, saques, exibir extratos e listar contas.

---

## 📌 Sobre o Projeto

O sistema simula operações bancárias por meio do terminal.  
Ele foi desenvolvido com foco na prática de **POO**, utilizando:

- Herança  
- Classes abstratas  
- Composição  
- Encapsulamento  
- Métodos de classe  
- Polimorfismo  

O fluxo geral do sistema permite:

- Criar usuários (clientes)
- Criar contas correntes
- Realizar saques e depósitos
- Registrar histórico de transações
- Exibir extratos de forma formatada

---

## 🧩 Funcionalidades

✔ Criar cliente pessoa física  
✔ Criar conta corrente vinculada a um cliente  
✔ Realizar depósitos  
✔ Realizar saques (com limites)  
✔ Exibir histórico de movimentações  
✔ Listar contas cadastradas  

---

## ▶️ Como Executar o Projeto
Siga os passos abaixo para executar o sistema bancário localmente:
### 1. Clonar o repositório
```bash
git clone https://github.com/Jezebel1990/banking-system-oop-python.git
```
### 2. Acessar o diretório
```bash
cd banking-system-oop-python
```
### 3. Executar o arquivo principal
```bash
python main.py
```
---

## ⚠️ Requisitos
Certifique-se de estar utilizando Python 3.12 ou superior.

Você pode verificar sua versão com:
```bash
python --version
```
---

## 🪙  Exemplo da Execução (Menu)
Ao rodar o programa, o seguinte menu será exibido:

```plaintext
================ MENU ================
[d]  Depositar
[s]  Sacar
[e]  Extrato
[nc] Nova conta
[lc] Listar contas
[nu] Novo usuário
[q]  Sair
=> 
💰 Exemplos de Operações
➤ Criar um cliente
powershell
Copiar código
Informe o CPF (somente número): 12345678900
Informe o nome completo: João da Silva
Informe a data de nascimento (dd-mm-aaaa): 10-05-1990
Informe o endereço: Rua A, 100 - Centro - SP/SP

=== Cliente criado com sucesso! ===
➤ Criar uma conta
arduino
Copiar código
Informe o CPF do cliente: 12345678900

=== Conta criada com sucesso! ===
➤ Depositar
arduino
Copiar código
Informe o CPF do cliente: 12345678900
Informe o valor do depósito: 200

=== Depósito realizado com sucesso! ===
➤ Sacar
arduino
Copiar código
Informe o CPF do cliente: 12345678900
Informe o valor do saque: 50

=== Saque realizado com sucesso! ===
➤ Extrato
powershell
Copiar código
================ EXTRATO ================

Deposito:
    R$ 200.00

Saque:
    R$ 50.00

Saldo:
    R$ 150.00
==========================================
```
--- 

## 📁​ Estrutura de Classes
A implementação utiliza as seguintes classes:
- Cliente
- Pessoa Fisica
- Conta
- Conta Corrente
- Transação (abstrata)
- Saque
- Depósito
- Histórico

Essa estrutura facilita extensões futuras, como contas poupança ou novas operações.

---
## 👩‍💻 Autora
Feito com ❤️ por [Jezebel Guedes](https://www.linkedin.com/in/jezebel-guedes/) 👋Vamos nos conectar!

