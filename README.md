# 📚 A Estante

Projeto pessoal. Sistema web para gerenciar uma **biblioteca comunitária**: acervo de livros, cadastro de leitores e controle de empréstimos e devoluções.

🔗 **Demo:** https://python-web-isaias.onrender.com

> A demo roda num plano gratuito: pode levar cerca de 1 minuto para abrir, e os dados voltam ao exemplo inicial de tempos em tempos.

## ✨ Funcionalidades
- **Login** com senha protegida por hash e páginas restritas a usuários logados
- **Painel** com resumo, empréstimos recentes e lista de **atrasados**
- **Livros:** cadastro, edição, busca por título/autor e controle de exemplares disponíveis
- **Leitores:** cadastro, edição e busca, com e-mail único
- **Empréstimos:** prazo de 14 dias, limite de 3 empréstimos ativos por leitor e registro de devolução
- **Regras de integridade:** livros e leitores com histórico não podem ser excluídos; o número de exemplares nunca fica abaixo dos que estão emprestados

## 🛠️ Tecnologias
Python 3.12 · Flask · SQLite · Jinja2 · HTML/CSS · Docker · Gunicorn · Render

## 🧱 Organização do código
| Arquivo | Responsabilidade |
|---|---|
| `app.py` | Rotas, validações e regras de negócio |
| `banco.py` | Todo o acesso ao banco (SQL só aqui, sempre com parâmetros `?` para evitar SQL injection) |
| `criar_banco.py` | Cria as tabelas e os dados de exemplo |
| `templates/` | Telas (HTML com Jinja2) |
| `static/` | CSS e arquivos estáticos |

## ▶️ Como rodar

**Localmente**
```bash
pip install -r requirements.txt
python criar_banco.py
python app.py
```
Acesse http://127.0.0.1:5000 e entre com o usuário `admin` (senha definida na variável `ADMIN_SENHA`).

**Com Docker**
```bash
docker build -t a-estante .
docker run -p 10000:10000 -e ADMIN_SENHA=sua-senha -e SECRET_KEY=um-texto-aleatorio a-estante
```
Acesse http://localhost:10000

## 📌 Próximos passos
- [ ] Testes automatizados com pytest
- [ ] Relatório de livros mais emprestados
- [ ] Exportar empréstimos para CSV

## 👤 Autor
**Isaías Andrés Troncoso** · [LinkedIn](https://www.linkedin.com/in/isaiasatroncoso/)
