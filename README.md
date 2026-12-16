# Sistema de Acesso Administrativo

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![VS Code](https://img.shields.io/badge/VS%20Code-0078d7?logo=visual-studio-code&logoColor=white)

Sistema simples em **Python** para cadastro de usuários com área restrita ao administrador. O projeto foi desenvolvido para praticar validação de entrada, controle de fluxo, estruturas de repetição e manipulação de listas.

> Projeto educacional: os dados ficam apenas em memória e as credenciais administrativas de demonstração estão definidas no código. Não utilize esta abordagem em um sistema real.

## ✨ Funcionalidades

- Login administrativo com limite de três tentativas
- Cadastro de usuários com nome, e-mail, senha e CPF
- Validação de domínio de e-mail, tamanho mínimo da senha e CPF com 11 dígitos
- Verificação de duplicidade nos dados cadastrados
- Listagem dos usuários cadastrados
- Menu para cadastrar, visualizar usuários ou encerrar o sistema

## 🛠️ Tecnologias e conceitos

- **Python 3**
- Estruturas de controle: `while`, `if`/`elif`/`else` e `for`
- Listas para armazenamento temporário
- F-strings para formatação da saída
- Validação de entrada de dados
- **VS Code** como editor de código

## 🗂️ Estrutura do projeto

```text
-Sistema-de-Acesso-Administrativo/
├── funçoes do administrador.py   # Código principal do sistema
└── README.md
```

## 🚀 Como executar

Pré-requisito: **Python 3** instalado.

```bash
git clone https://github.com/kayke7899-cmd/-Sistema-de-Acesso-Administrativo.git
cd -- -Sistema-de-Acesso-Administrativo
python "funçoes do administrador.py"
```

No Linux e no macOS, use `python3` no lugar de `python`, se necessário.

Para testar o acesso administrativo de demonstração, utilize as credenciais definidas no código-fonte.

## 💻 Exemplo de uso

```text
=== ACESSO RESTRITO AO ADMINISTRADOR ===

Digite o email do administrador: admin@sistema.com
Digite a senha do administrador: 123456

Acesso de Administrador concedido!

Escolha uma opção:
1 - Cadastrar usuário
2 - Verificar usuários cadastrados
3 - Sair do sistema
```

## 👤 Autor

**Kayke Augusto** — estudante de Análise e Desenvolvimento de Sistemas

- GitHub: [@kayke7899-cmd](https://github.com/kayke7899-cmd)
- LinkedIn: [Kayke Augusto](https://www.linkedin.com/in/kayke-augusto-473264413)

---

Projeto desenvolvido para fins educacionais.
