# Os meus projetos

Painel para organizar os projetos em andamento, publicado com GitHub Pages.
Tem duas vistas: Kanban (por estado) e Lista (ordenável por coluna).

Site: https://chibs123.github.io/projetos/

## Como atualizar

Edita `projects.json` diretamente no GitHub (ícone do lápis) e faz commit.
A página atualiza ao fim de cerca de um minuto.

## Formato de cada projeto

```json
{
  "nome": "Nome do projeto",
  "estado": "em-curso",
  "prioridade": "alta",
  "descricao": "O que é, numa frase",
  "proximoPasso": "O que fazer a seguir",
  "progresso": 40,
  "tags": ["trabalho", "c#"],
  "link": "https://github.com/utilizador/repo",
  "atualizado": "2026-12-11"
}
```

| Campo | Obrigatório | Valores |
|---|---|---|
| `nome` | sim | texto |
| `estado` | sim | `ideia`, `em-curso`, `pausa`, `concluido` |
| `prioridade` | não | `alta`, `media`, `baixa` |
| `descricao` | não | texto curto |
| `proximoPasso` | não | texto curto |
| `progresso` | não | número de 0 a 100 |
| `tags` | não | lista de textos |
| `link` | não | URL (repositório, site…) |
| `atualizado` | não | data `AAAA-MM-DD` |

Os projetos ficam dentro de `[ ]`, separados por vírgulas.
