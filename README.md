# Sistema de Gerenciamento de Usuários

Uma aplicação web Flask para gerenciamento de usuários com operações CRUD (Create, Read, Update, Delete).

## Descrição

Esta aplicação permite:
- Adicionar novos usuários com nome e email
- Visualizar lista de usuários cadastrados
- Editar informações de usuários existentes
- Deletar usuários do sistema

## Pré-requisitos

Antes de executar a aplicação, certifique-se de ter instalado:

- Python 3.7 ou superior
- pip (gerenciador de pacotes do Python)

## Instalação

### 1. Clone ou baixe o projeto

```bash
git clone git@github.com:AntonioSebastiaoPedro/crud_users_flask.git
cd roteirizador
```

### 2. Crie um ambiente virtual (recomendado)

```bash
# No Linux/Mac
python3 -m venv venv
source venv/bin/activate

# No Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Instale as dependências

```bash
pip install flask flask-sqlalchemy
```

## Estrutura do Projeto

```
roteirizador/
├── app.py                 # Arquivo principal da aplicação
├── templates/
│   ├── index.html        # Página principal
│   └── edit.html         # Página de edição
├── crud.db              # Banco de dados SQLite (criado automaticamente)
└── README.md            # Este arquivo
```

## Como Executar

### 1. Ative o ambiente virtual (se criado)

```bash
# No Linux/Mac
source venv/bin/activate

# No Windows
venv\Scripts\activate
```

### 2. Execute a aplicação

```bash
python app.py
```

### 3. Acesse a aplicação

Abra seu navegador e acesse:
```
http://localhost:5000
```

ou

```
http://127.0.0.1:5000
```

## Funcionalidades

### Adicionar Usuário
- Na página principal, preencha o formulário com nome e email
- Clique em "Adicionar Usuário"

### Visualizar Usuários
- Todos os usuários cadastrados são exibidos na página principal
- Se não houver usuários, será exibida uma mensagem informativa

### Editar Usuário
- Clique no botão "Editar" ao lado do usuário desejado
- Modifique as informações no formulário
- Clique em "Salvar Alterações" ou "Cancelar"

### Deletar Usuário
- Clique no botão "Deletar" ao lado do usuário desejado
- Confirme a ação na janela de confirmação

## Tecnologias Utilizadas

- **Flask**: Framework web para Python
- **Flask-SQLAlchemy**: ORM para gerenciamento do banco de dados
- **SQLite**: Banco de dados leve e embutido
- **Bootstrap 5**: Framework CSS para interface responsiva
- **HTML5/CSS3**: Estrutura e estilização das páginas

## Banco de Dados

A aplicação utiliza SQLite como banco de dados, que é criado automaticamente na primeira execução. O arquivo `crud.db` será gerado na raiz do projeto.

### Estrutura da Tabela User:
- `id`: Chave primária (integer)
- `name`: Nome do usuário (string, obrigatório)
- `email`: Email do usuário (string, único, obrigatório)

## Desenvolvimento

### Modo Debug
A aplicação está configurada para executar em modo debug por padrão, o que permite:
- Recarregamento automático quando arquivos são modificados
- Mensagens de erro detalhadas
- Debug toolbar (se instalada)

### Personalização
Para personalizar a aplicação:
1. Modifique os templates HTML em `templates/`
2. Ajuste as rotas e lógica de negócio em `app.py`
3. Adicione novos campos ao modelo `User` conforme necessário

## Solução de Problemas

### Erro de Porta em Uso
Se a porta 5000 estiver em uso, você pode especificar uma porta diferente:
```bash
python app.py
# Ou modifique app.run(debug=True, port=5001) no arquivo app.py
```

### Problemas com Banco de Dados
Se houver problemas com o banco de dados:
1. Delete o arquivo `crud.db`
2. Execute a aplicação novamente para recriar o banco

### Dependências em Falta
Se encontrar erros de importação:
```bash
pip install flask flask-sqlalchemy
```

## Contribuição

Para contribuir com o projeto:
1. Faça um fork do repositório
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abra um Pull Request

## Licença

Este projeto está sob licença MIT. Veja o arquivo LICENSE para mais detalhes.
