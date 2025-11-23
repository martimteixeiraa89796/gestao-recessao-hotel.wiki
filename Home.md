# Documentação Técnica — Gestão de Recepção de Hotel

## 1. Visão Geral do Sistema

Este projeto consiste num software desenvolvido em Python com SQLite para auxiliar na gestão da recepção de hotéis, permitindo:

* registo de clientes
* gestão de quartos
* criação e controlo de reservas
* atualização e consulta de dados operacionais
* verificação automática da estrutura da base de dados

O objetivo é fornecer uma aplicação simples, modular e de fácil manutenção.
## 2. Arquitetura do Projeto

A estrutura do repositório está organizada por módulos, cada um responsável por uma parte específica do sistema:

![Estrutura ficheiro](https://github.com/user-attachments/assets/21645778-199a-4065-8c10-3679dd534eaf)

O projeto segue o padrão CRUD (Create, Read, Update, Delete), garantindo simplicidade e clareza na organização do código.

# 3. Base de Dados (SQLite)

A aplicação utiliza uma base de dados SQLite, por ser leve, integrada em Python e não exigir instalação externa.

## 3.1 Visão geral

![Base de dados](https://raw.githubusercontent.com/martimteixeiraa89796/gestao-recessao-hotel/refs/heads/main/Screenshot%202025-11-23%20202130.png)

A aplicação usa uma base de dados SQLite para armazenar:

* Clientes
* Quartos e Tipos de Quarto
* Tipos de Cama e relação Quarto<->Camas
* Funcionários e Funções
* Horários dos funcionários
* Reservas e Hóspedes ligados às reservas

As queries de criação vieram do módulo `funcoes_sqlite_create.py`.

## 3.2 Lista de tabelas

`Tipo_Cama`

* Campos
> * `Num_Tipo_Cama` - INT, PK
> * `Nome_Tipo_Cama` - VARCHAR(100)
* Chave primária: `Num_Tipo_Cama`

`Tipo_Quarto`

* Campos
> * `Num_Tipo_Quarto` - INT, PK
> * `Nome_Tipo_Quarto` - VARCHAR(50)
* Chave primária: `Num_Tipo_Quarto`

`Quarto`

* Campos
> * `Num_Quarto` - INT (identificador do quarto)
> * `Num_Tipo_Quarto` - INT, FK -> `Tipo_Quarto(Num_Tipo_Quarto`)
> * `Preco` - Decimal(10,2)
> * `Ocupado` - VARCHAR(15) (ex.: "Sim"/"Não" ou "livre"/"ocupado")
* PK: `Num_Quarto`
* FK: `Num_Tipo_Quarto` -> `Tipo_Quarto`

`Cliente`

* Campos
> * `NIF` - INT, PK
> * `Nome_Cliente` - VARCHAR(50)
> * `Telefone` - VARCHAR(15)

`Tipo_Reserva`

* Campos
> * `Num_Tipo_Reserva` - INT, PK
> * `Nome_Tipo_Reserva` - VARCHAR(50)

`tipo_Camas`

* Campos
> * `Num_Quarto` - INT, FK -> `Quarto(Num_Quarto)`
> * `Num_Tipo_Cama` - INT, FK -> `Tipo_Cama(Num_Tipo_Cama)`

`Funcoes`

* Campos
> * Num_Funcao - INT, PK
> * Nome_Funcao - VARCHAR(50)

`Funcionario`

* Campos
> * `Num_Funcionario` - INT, PK
> * `Nome_Funcionario` - VARCHAR(50)
> * `Num_funcao` - INT, FK -> `Funcoes(Num_Funcao)`

`Horario`

* Campos
> * `Num_funcionario` - INT, FK -> `Funcionario(Num_Funcionario)`
> * `Comeca` - datetime
> * `Acaba` - datetime
> * `Folga` - varchar(15)

`Reserva`

* Campos
> * `Num_Reserva` - INT, PK
> * `Num_Tipo_Reserva` - INT, FK -> `Tipo_Reserva`
> * `Check_in` - datetime
> * `Check_out` - datetime
> * `Num_Funcionario` - INT, FK -> `Funcionario(Num_Funcionario)`

`Hospedes`

* Campos
> * `Num_Reserva` - INT, FK -> `Reserva(Num_Reserva)`
> * `NIF` - INT, FK -> `Cliente(NIF)`
> * `Reservado_Em_Nome` - varchar(20)
> * `Num_Quarto` - INT, FK -> `Quarto(Num_Quarto)`

## 4. Módulos Técnicos

### 4.1 Create / Insert

Ficheiros:
* `funcoes_sqlite_create.py`
* `funcoes_sqlite_insert.py`

Responsáveis por:
* criar entidades (quando aplicável)
* inserir novos registos na base de dados

### 4.2 Read

Ficheiro:
* `funcoes_sqlite_select.py`

Funções para:
* obter listas de clientes
* verificar quartos disponíveis
* consultar reservas
* recuperar qualquer dado para exibição ou validação

### 4.3 Update

Ficheiro:
* `funcoes_sqlite_update.py`

Utilizado para:
* alterar dados de clientes
* atualizar o estado de um quarto
* modificar datas ou informações de reserva

### 4.4 Delete

Ficheiro:
* `funcoes_sqlite_delete.py`

Permite:
* apagar reservas
* remover clientes que já não estão ativos
* libertar/quebrar associações entre dados

## 5. Script de Verificação da Base de Dados

Ficheiro: `verificar_e_atualizar_bd.py`

Este módulo é responsável por:

* verificar se a base de dados já existe
* confirmar se as tabelas estão criadas corretamente
* criar tabelas em falta
* atualizar estruturas conforme necessário

Funciona como um sistema automático de setup e manutenção da BD.

## 6. Ficheiro Principal

O `main.py` atua como ponto de entrada da aplicação.

Dependendo da tua versão, ele executa:
* menus ou interface de terminal
* chamadas às funções CRUD
* operações principais da recepção do hotel

# Guia de Utilização da Aplicação

## 1. Iniciar a aplicação

Para começar, basta executar: `python main.py`

Ao iniciar, o programa:
1. Verifica automaticamente se a base de dados existe
2. Cria ou atualiza as tabelas necessárias (usando `verificar_e_atualizar_bd.verificador_tabelas()`)

Depois disso, o menu principal aparece.

## 2. Menu Principal

O utilizador vê um menu com 4 opções:

1. Visualizar dados
2. Atualizar dados
3. Inserir dados
4. Apagar dados

A navegação funciona selecionando um número ou opção através do módulo `ferramentas_escolha`.

## 3. Visualizar dados

Ao escolher "**Visualizar dados**", aparecem duas opções:

* Ver Tabelas -> mostra todas as tabelas disponíveis e seleciona uma para ver todos os seus registos (usa `funcoes_sqlite_select.select_geral_escolha()`)
* Dados específicos -> _ainda não está disponível_

Após mostrar os dados, o sistema espera que primes **Enter**.

## 4. Atualizar dados

A opção "**Atualizar dados**" abre o módulo:
* `funcoes_sqlite_update.update_geral_escolha()`

Aqui podes:
* escolher a tabela
* escolher o campo
* escrever o novo valor
* definir qual registo queres alterar

## 5. Inserir dados

A opção "**Inserir dados**" chama:
* `funcoes_sqlite_insert.mapeador_inserts()`

O processo é:
1. Escolher a tabela onde queres inserir dados
2. Preencher os campos solicitados
3. Confirmar a operação
Cada tabela tem a sua lógica de inserção.

## 6. Apagar dados

Se escolheres "**Apagar dados**", aparecem duas opções:
* Apagar todos os dados -> elimina todos os registos de uma tabela (usa `limpar_tabela_geral_escolha()`)
* Apagar dado específico -> apaga um registo à tua escolha (usa `delete_geral_escolha()`)

O sistema irá pedir:
* qual tabela queres limpar
* ou qual item queres eliminar

## 7. Continuar

Depois de qualquer operação, o programa pede: _Prima Enter para continuar..._

Isso serve para voltar ao menu principal.