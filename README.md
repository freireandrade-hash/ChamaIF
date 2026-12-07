# ChamaIF – Sistema de chamados de manutenção

Trabalho Final – Entrega 1 (Protótipo) · IFRN, campus Pau dos Ferros

## Integrantes

- Victor Gabriel Freire Andrade

## Trilha escolhida

Gestão de serviços e manutenção do campus (sistema de chamados)

## O problema real

No campus, quando uma lâmpada queima, uma torneira vaza ou um ar-condicionado para de funcionar, o aviso costuma ser feito de boca em boca ou por mensagens soltas. Isso causa três problemas:

- o pedido se perde e ninguém sabe quem ficou de resolver;
- quem pediu não sabe se o problema foi visto ou resolvido;
- a equipe de manutenção não consegue priorizar o que é urgente.

O **ChamaIF** centraliza esses pedidos. Qualquer pessoa do campus abre um chamado, informa o local e a prioridade, e acompanha o status até a resolução (Aberto, Em andamento, Resolvido). A manutenção vê todos os chamados em uma lista e registra o histórico de cada atendimento.

## Protótipo com IA

Link do protótipo: [colar aqui o link publicado]

Telas (prints na pasta `docs/prints/`):

| Tela | Arquivo | O que mostra |
|---|---|---|
| Login | `docs/prints/01-login.png` | E-mail e senha |
| Listagem | `docs/prints/02-listagem.png` | Tabela de chamados com filtro por status |
| Detalhe | `docs/prints/03-detalhe.png` | Dados do chamado e histórico |
| Cadastro | `docs/prints/04-cadastro.png` | Formulário de novo chamado |

![Login](docs/prints/01-login.png)
![Listagem](docs/prints/02-listagem.png)
![Detalhe](docs/prints/03-detalhe.png)
![Cadastro](docs/prints/04-cadastro.png)

## Modelagem do banco

```mermaid
erDiagram
    USUARIO ||--o{ CHAMADO : "solicita"
    USUARIO ||--o{ CHAMADO : "atende (técnico)"
    USUARIO ||--o{ COMENTARIO : "escreve"
    LOCAL ||--o{ CHAMADO : "recebe"
    CATEGORIA ||--o{ CHAMADO : "classifica"
    CHAMADO ||--o{ COMENTARIO : "tem"

    USUARIO {
        int id PK
        string nome
        string email
        string senha_hash
        string perfil "solicitante | tecnico | admin"
    }
    LOCAL {
        int id PK
        string nome
        string bloco
    }
    CATEGORIA {
        int id PK
        string nome
    }
    CHAMADO {
        int id PK
        string titulo
        string descricao
        string prioridade "baixa | media | alta"
        string status "aberto | em_andamento | resolvido"
        datetime data_abertura
        datetime data_conclusao
        int solicitante_id FK
        int tecnico_id FK
        int local_id FK
        int categoria_id FK
    }
    COMENTARIO {
        int id PK
        string texto
        datetime data
        int chamado_id FK
        int usuario_id FK
    }
```

**Decisões de modelagem**

- `CHAMADO` tem duas ligações com `USUARIO`: quem solicitou (`solicitante_id`) e quem atende (`tecnico_id`, vazio até alguém assumir).
- `LOCAL` e `CATEGORIA` são tabelas separadas para não repetir texto e permitir filtros e relatórios.
- `COMENTARIO` guarda o histórico de cada chamado, com autor e data.
- `perfil` em `USUARIO` define o que cada pessoa pode fazer (abrir, atender, administrar).

## Como usamos IA

- **Ferramenta:** Claude (Anthropic).
- **Prompt:** "Crie um protótipo de um sistema de chamados de manutenção para um campus de instituto federal, com 4 telas: login, listagem com filtro por status, detalhe do chamado e cadastro. Depois proponha o modelo de banco de dados com entidades, atributos e relacionamentos."
- **O que ficou:**
  - as 4 telas e a navegação entre elas;
  - os três status (Aberto, Em andamento, Resolvido);
  - as 5 entidades do banco: Usuário, Local, Categoria, Chamado e Comentário.
- **O que mudou:** [o grupo preenche com o que alterou depois de revisar, por exemplo: campos adicionados ou removidos, nomes, cores, regras de perfil]
