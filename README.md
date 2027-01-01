 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=200&color=0:050816,50:101B3D,100:00D9FF&text=FarmaGest%C3%A3o&fontColor=FFFFFF&fontSize=55&fontAlignY=45&animation=fadeIn&stroke=00D9FF&strokeWidth=1" width="100%" />

### Sistema de gerenciamento de operações farmacêuticas

**Gestão integrada de vendas, clientes, produtos, estoque e equipe.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Reflex](https://img.shields.io/badge/Reflex-5A45FF?style=for-the-badge&logo=react&logoColor=white)](https://reflex.dev/)
[![Xano](https://img.shields.io/badge/Xano-FF6D5A?style=for-the-badge)](https://www.xano.com/)
[![HTTPX](https://img.shields.io/badge/HTTPX-222222?style=for-the-badge&logo=python&logoColor=white)](https://www.python-httpx.org/)
[![OpenSpec](https://img.shields.io/badge/OpenSpec-00D9FF?style=for-the-badge&logoColor=black)](https://github.com/Fission-AI/OpenSpec)

</div>

---

## 📌 Sobre o projeto

O **FarmaGestão** é um aplicativo web desenvolvido como projeto acadêmico na disciplina de Innovation Lab, do curso de Sistemas de Informação da Faculdade Impacta.

A aplicação foi criada para centralizar e organizar as operações internas de uma farmácia, reunindo funcionalidades de gerenciamento de vendas, clientes, produtos, estoque, fornecedores e colaboradores.

O sistema possui diferentes níveis de acesso, divididos entre **gestor e colaborador**, permitindo que cada perfil utilize somente as funcionalidades correspondentes às suas responsabilidades.

O frontend foi desenvolvido em Python utilizando Reflex, enquanto o Xano é responsável pelo backend, banco de dados e disponibilização das APIs.

## 🖥️ Demonstração do sistema

<div align="center">

### Tela de login

<img src="docs/imagens/login.png" width="85%" alt="Tela de login do FarmaGestão" />

### Dashboard do gestor

<img src="docs/imagens/dashboard.png" width="85%" alt="Dashboard do gestor" />

*Painel com indicadores de vendas, produtos, estoque e colaboradores.*

</div>

### Principais módulos

<table>
<tr>
<td width="50%" align="center">

**📦 Controle de estoque**

<img src="docs/imagens/estoque.png" width="100%" alt="Tela de estoque" />

</td>
<td width="50%" align="center">

**💊 Gestão de produtos**

<img src="docs/imagens/produtos.png" width="100%" alt="Tela de produtos" />

</td>
</tr>
<tr>
<td width="50%" align="center">

**🏭 Fornecedores**

<img src="docs/imagens/fornecedores.png" width="100%" alt="Tela de fornecedores" />

</td>
<td width="50%" align="center">

**💳 Registro de vendas**

<img src="docs/imagens/vendas.png" width="100%" alt="Tela de vendas" />

</td>
</tr>
</table>

---

## ⚙️ Funcionalidades

### Gestão de produtos e estoque

- Cadastro e gerenciamento de produtos e categorias.
- Consulta de disponibilidade em estoque.
- Identificação de produtos com estoque crítico.
- Atualização automática do estoque após a confirmação de uma venda.
- Bloqueio de vendas quando não existe quantidade suficiente em estoque.

### Gestão de vendas

- Registro de vendas presenciais e online.
- Diferentes formas de pagamento: dinheiro, cartão e Pix.
- Cálculo automático do valor total.
- Consulta ao histórico de vendas.
- Identificação do colaborador responsável pela venda.
- Regras específicas para medicamentos controlados, exigindo cliente cadastrado e número da receita.

### Gestão de clientes

- Cadastro e consulta de clientes.
- Gerenciamento de endereços.
- Associação de clientes às vendas.

### Gestão de fornecedores

- Cadastro, consulta e gerenciamento de fornecedores.

### Gestão de equipe

- Cadastro de colaboradores.
- Inativação e reativação de funcionários.
- Controle de permissões por perfil.
- Consulta de informações da equipe.

### Dashboard gerencial

- Indicadores de vendas.
- Quantidade de itens vendidos.
- Identificação de produtos com estoque crítico.
- Acompanhamento de colaboradores ativos.

---

## 🔐 Controle de acesso

O FarmaGestão utiliza diferentes níveis de permissão para separar as responsabilidades dentro da aplicação.

| Funcionalidade | Gestor | Colaborador |
|---|:---:|:---:|
| Dashboard gerencial | ✅ | ❌ |
| Histórico de vendas | ✅ | ❌ |
| Gerenciamento de produtos | ✅ | ❌ |
| Gerenciamento de fornecedores | ✅ | ❌ |
| Gerenciamento da equipe | ✅ | ❌ |
| Consulta de estoque | ✅ | ✅ |
| Cadastro de clientes | ❌ | ✅ |
| Registro de vendas | ❌ | ✅ |
| Consulta de vendas | ❌ | ✅ |
| Alteração dos próprios dados de acesso | — | ✅ |

O cliente é mantido como registro cadastral da aplicação, não possuindo acesso próprio ao sistema.

---

## 🧰 Tecnologias utilizadas

<div align="center">

[![Python](https://skillicons.dev/icons?i=python&theme=dark)](https://www.python.org/)
[![Git](https://skillicons.dev/icons?i=git&theme=dark)](https://git-scm.com/)
[![GitHub](https://skillicons.dev/icons?i=github&theme=dark)](https://github.com/)
[![VS Code](https://skillicons.dev/icons?i=vscode&theme=dark)](https://code.visualstudio.com/)

</div>

| Tecnologia | Aplicação no projeto |
|---|---|
| Python | Linguagem principal do frontend |
| Reflex | Construção da interface web |
| Xano | Backend, banco de dados e APIs |
| XanoScript | Definição de estruturas e funcionalidades no Xano |
| HTTPX | Comunicação com as APIs |
| OpenSpec | Organização e especificação de mudanças |
| Git e GitHub | Versionamento e colaboração |

### Desenvolvimento orientado por especificações

O projeto também utilizou **OpenSpec**, uma abordagem de desenvolvimento orientado por especificações (*Spec-Driven Development*).

Essa metodologia ajudou a organizar requisitos, documentar alterações e estruturar o desenvolvimento de funcionalidades antes de sua implementação.

---

## 🏗️ Estrutura do projeto

```text
PharmaGest-o/
│
├── .github/                 # Configurações e recursos do GitHub
├── .agents/                 # Recursos de apoio ao desenvolvimento
│
├── api/                     # Comunicação e integração com o Xano
│
├── connectdrogs/            # Aplicação frontend em Reflex
│
├── docs/
│   ├── imagens/             # Capturas de tela da aplicação
│   ├── prototipo/           # Protótipo visual
│   ├── banco-de-dados.dbml  # Modelo do banco de dados
│   ├── domain-model.md      # Modelo de domínio
│   └── project-overview.md  # Visão geral do projeto
│
├── openspec/
│   ├── changes/             # Histórico de mudanças
│   └── specs/               # Especificações das funcionalidades
│
├── tests/                   # Testes automatizados
│
├── xano/
│   ├── api/                 # Endpoints
│   ├── function/            # Funções
│   └── table/               # Estruturas de tabelas
│
├── .env.example
├── .gitignore
├── requirements.txt
└── rxconfig.py
```

---

## 🚀 Como executar o projeto

### Pré-requisitos

- Python 3.10 ou superior.
- Conta e workspace configurado no Xano.
- Git instalado.

### 1. Clone o repositório

```bash
git clone https://github.com/gustavopedrosa-dev/PharmaGest-o.git
```

### 2. Acesse a pasta do projeto

```bash
cd PharmaGest-o
```

### 3. Crie um ambiente virtual

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Instale as dependências

```bash
pip install -r requirements.txt
```

### 5. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e configure o endereço do workspace Xano:

```env
XANO_BASE_URL=https://seu-workspace.xano.io
```

Substitua o endereço pelo endereço real do seu workspace.

### 6. Execute a aplicação

```bash
reflex run --env prod --single-port
```

> **Importante:** a aplicação depende de um workspace Xano configurado corretamente. O repositório não disponibiliza uma demonstração pública hospedada.

---

## 📚 Documentação

O projeto possui documentação complementar para apoiar o entendimento da arquitetura e das regras de negócio:

- `docs/project-overview.md` — visão geral do projeto.
- `docs/domain-model.md` — modelo de domínio.
- `docs/banco-de-dados.dbml` — estrutura do banco de dados.
- `openspec/specs/` — especificações das funcionalidades.
- `openspec/changes/` — histórico de propostas e alterações.

---

## ⚠️ Limitações conhecidas

O projeto foi desenvolvido como um MVP acadêmico. Algumas funcionalidades não fazem parte do escopo atual:

- Controle de lotes e datas de validade.
- Ordens de compra e movimentações detalhadas de estoque.
- Cadastro completo de receitas médicas.
- Parcelamento e conciliação de pagamentos.
- Edição ou exclusão de vendas já confirmadas.
- Autenticação individual para clientes.

---

## 👨‍💻 Equipe e contribuições

Projeto desenvolvido em grupo para a disciplina de Innovation Lab, no curso de Sistemas de Informação da Faculdade Impacta.

| Integrante |
|---|
| Vinícius de Faria Leal |
| Sérgio Teresa Sebastião |
| **Gustavo Pedrosa Alves** |
| Luan Santiago Papaterra |

### Minha participação

Durante o desenvolvimento do FarmaGestão, participei principalmente da estruturação do backend e da integração com o Xano, incluindo:

- Criação e organização de tabelas e relacionamentos do banco de dados.
- Desenvolvimento e integração de APIs.
- Utilização de XanoScript na estruturação das funcionalidades.
- Aplicação do OpenSpec para especificação e organização das mudanças.
- Colaboração na construção e evolução da aplicação.

---

<div align="center">

### Desenvolvido com tecnologia e colaboração.

**FarmaGestão — Innovation Lab | Sistemas de Informação**

[![GitHub](https://img.shields.io/badge/GitHub-Gustavo_Pedrosa-181717?style=for-the-badge&logo=github)](https://github.com/gustavopedrosa-dev)

</div>
