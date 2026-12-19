# ADR-007 — Três pacotes independentes, sem concurso no código

**Status:** aceito em 2026-12-14 (decidido pelo operador; emenda o
[ADR-005](ADR-005-vade-mecum-em-tres-etapas.md) e o [ADR-006](ADR-006-curadoria-em-json-e-render-deterministico.md))

## Problema

O projeto nasceu para o concurso OJ 2026 (TJSP), e a prova foi cancelada. A meta de prazo, os
tópicos `topicos-oj/2` e o contrato `questoes-oj/1` ligam a ferramenta a esse concurso. O
extrator de questões (item 14) entraria no mesmo pacote `vademecum`, que já mistura duas
coisas: a extração da lei (Etapas 1 e 2) e o vade mecum (Etapa 3: curadoria, `renderizar`,
`conferir`). Em `src/vademecum/`, `render.py`, `curadoria.py` e `conferencia.py` importam
`modelo.py`, e `render.py` importa `recorte.interpretar`.

## Opções discutidas

| Opção | A favor | Contra |
|---|---|---|
| Tudo em `vademecum`, questões num subpacote | Nada a mover | O acoplamento cresce e o nome do todo é o de uma parte |
| Dois repositórios | Independência total | O comum vira pacote publicado ou cópia; o processo é duplicado |
| Um repositório, pacotes sob o namespace `estudo` | Independência verificável por teste; processo e portões únicos | Mover o código e trocar os imports |

## Decisão

1. **Uma distribuição, `estudo`, com quatro pacotes:**
   - `estudo.leis`: extração da legislação (fonte, normalizador, parser, perfis, notas,
     vigência, validador). Fontes: HTML e `.mht` do Planalto, e PDF no M9.
   - `estudo.questoes`: extração de questões de prova. Entrada: **sempre** PDF ou markdown com
     as questões. Primeira fonte: PDF de aula do Estratégia, só a seção de questões.
   - `estudo.vademecum`: Etapa 3 (tópicos, curadoria, `renderizar`, `conferir`).
   - `estudo.comum`: o que mais de um pacote usa.
2. **`leis`, `questoes` e `vademecum` não importam uns aos outros**, só `estudo.comum`. Um teste
   de importação garante isso. O `vademecum` lê a base e o recorte **pelo JSON**.
3. **O contrato da base mora em `estudo.comum.contrato`**: `Base`, `No`, `Nota`, `Local`,
   `Norma`, `Metadados`, `Recorte`, `Relatorio`, `EntradaRelatorio`, `ErroFonte`, os ids,
   `para_json` e `de_json`. É contrato publicado, não código interno: quem escreve (`leis`) e
   quem lê (`vademecum`) usam a mesma definição. `LinhaFonte` e `FonteLida` são internos da
   extração e ficam em `leis`.
4. **O recorte por faixa (`interpretar`, `recortar`) opera só sobre o contrato** e vai para
   `estudo.comum`. A montagem da faixa a partir dos tópicos (`expressao_dos_topicos`) é do
   `vademecum`.
5. **Um módulo só sobe para `comum` quando o segundo pacote precisa dele.** O leitor de PDF nasce
   em `questoes`; sobe quando o M9 o usar em `leis`.
6. **Nenhum concurso no código.** Tópicos e curadoria são entrada; o OJ 2026 fica como uma
   instância de dados (`dados/*/oj26/`, `claude/topicos-oj2026.json`), usada como exemplo real e
   teste de regressão.
7. **Questões saem em `questoes/1`**, genérico: a forma do `questoes-oj/1` (enunciado,
   alternativas, gabarito, `comentario` literal, fonte) com `materia` em texto livre e sem os
   tópicos do OJ. O painel Estudo OJ 2026 deixa de ser consumidor obrigatório.

## Consequências

- A CLI passa a ser `estudo <pacote> <comando>` (`estudo leis extrair`, `estudo vademecum
  renderizar`, `estudo questoes extrair`), e o `python -m vademecum` sai. O README, o CLAUDE.md,
  a skill `vade-mecum` e o `docs/etapa3/` são atualizados na mesma reestruturação.
- O JSON das bases e dos recortes **não muda**: a sincronia de `dados/` e o snapshot provam a
  mudança. Não há campo com o nome do pacote no JSON.
- A meta de 14/03/2027 e a prioridade das normas do edital saem do PENDENCIAS.
- `docs/schema-questoes-json.md` é reescrito para o `questoes/1` na spec do item 14.

## Histórico

- 2026-12-14: criado.
