# Spec — Três pacotes independentes, sem concurso no código

> Decisão que executa: [ADR-007](../../decisoes/ADR-007-tres-pacotes-sem-concurso.md). Item: PENDENCIAS #24.
> Escrita em 2026-12-14 contra `60020f9`, branch `claude/quirky-knuth-9zkjgp`.
> Fechada a última fase, este arquivo é apagado (o git preserva).

## Problema

Hoje tudo está no pacote `vademecum` (`src/vademecum/`, 2.745 linhas), em que a extração da lei
e a Etapa 3 se importam diretamente:
- `render.py:17`, `render.py:26`, `curadoria.py:14` e `conferencia.py:13` importam
  `vademecum.modelo`;
- `render.py:27` importa `vademecum.recorte.interpretar`;
- a CLI única (`cli.py:51-83`) junta `extrair`, `recortar`, `conferir` e `renderizar`.

O extrator de questões (item 14) precisa de um lugar que não dependa de nenhum dos dois. O
operador decidiu (ADR-007) separar em `estudo.comum`, `estudo.leis`, `estudo.questoes` e
`estudo.vademecum`, sem concurso no código.

## Estado final

1. `src/vademecum/` não existe mais. O código está em `src/estudo/{comum,leis,questoes,vademecum}/`,
   e a distribuição do `pyproject.toml` se chama `estudo`.
2. Um teste de fronteira (`tests/unit/test_fronteira.py`) lê os imports com `ast` e falha se
   `leis`, `questoes` ou `vademecum` importar outro desses três.
3. A CLI é `estudo leis extrair|recortar`, `estudo vademecum recortar|renderizar|conferir` e
   `python -m estudo`. O pacote `estudo.questoes` existe, vazio, sem subcomando.
4. A **sincronia de `dados/`** e o **snapshot dos enxertos** passam **sem regravar nada**: é a
   prova de que o comportamento não mudou.
5. Portões verdes no Python 3.12 (`.venv/bin/pytest`).

## Fora do escopo, de propósito

- **O extrator de questões.** Ele é o item 14, com spec própria e a amostra do Estratégia.
- **O leitor de PDF.** Ele nasce no item 14, dentro de `questoes` (ADR-007, decisão 5).
- **Mudar o JSON da base, do recorte, da curadoria ou do HTML.** Esta spec só move código.
- **Renomear o repositório** `vade-mecum-extractor` no GitHub, que é decisão do operador.
- **Os dados do OJ** (`dados/*/oj26/`, `claude/topicos-oj2026.json`) ficam onde estão, como
  instância (ADR-007, decisão 6).

## Contrato

- **CLI (incompatível):** sai `python -m vademecum <cmd>` e entra `estudo <pacote> <cmd>`. As
  opções de cada comando não mudam. O `--topicos/--materia` sai do `recortar` de `leis` e passa
  para o `recortar` de `vademecum`, porque montar a faixa a partir dos tópicos é coisa da Etapa 3.
- **Python:** `estudo.comum.contrato` substitui `vademecum.modelo` para quem lê a base, e
  `estudo.leis.fonte` recebe `LinhaFonte` e `FonteLida`.
- **JSON e perfil `.toml`:** sem mudança. Os perfis vão para `estudo/leis/perfis/`, e o
  `resources.files` de `perfil.py:63` e de `render.py:50` (CSS) segue o novo caminho.
- **Consumidores:** a Etapa 3 (`docs/etapa3/`, skill `vade-mecum`) troca os comandos. O JSON que
  ela lê é o mesmo.

## Fases

Ordem: aditivo, depois consumidores, depois remoção. Até a fase 4, `vademecum.*` re-exporta dos
novos módulos, para o sistema ficar de pé a cada commit.

| # | Fase | Toca | Aceite | Modelo | Feito |
|---|---|---|---|---|---|
| 1 | `estudo.comum`: `contrato.py` (os tipos e funções de contrato de `modelo.py` listados no ADR-007, decisão 3) e `recorte.py` (`interpretar`, `recortar`, sem `expressao_dos_topicos`). `vademecum.modelo` e `vademecum.recorte` re-exportam. `pyproject` empacota `src/estudo` | ~6 arquivos | portões verdes; `test_modelo`/`test_recorte` importam de `estudo.comum` | Sonnet | |
| 2 | `estudo.leis`: move `fontes/html`, `normalizador`, `parser`, `perfil`, `perfis/`, `notas`, `vigencia`, `validador`, mais `fonte.py` com `LinhaFonte` e `FonteLida`. Re-exports em `vademecum.*`. Testes unitários dessas peças apontam para `estudo.leis`. **Exceção declarada:** renomeação mecânica, ~20 arquivos | ~20 arquivos | portões verdes; snapshot e sincronia sem regravar | Sonnet | |
| 3 | `estudo.vademecum`: move `curadoria`, `render`, `conferencia`, `estilo/` e `expressao_dos_topicos` (para `topicos.py`). Importa só `estudo.comum` | ~8 arquivos | portões verdes; `grep -rn "estudo.leis" src/estudo/vademecum` vazio | Sonnet | |
| 4 | CLI `estudo <pacote> <cmd>`: `estudo/cli.py` (raiz, despacha), `leis/cli.py`, `vademecum/cli.py`, `estudo/__main__.py`, `[project.scripts] estudo`. Apaga `src/vademecum/`. `test_cli`, `test_dados_versionados`, `test_snapshot`, `test_smoke` e o `conftest` de aceite usam a CLI nova. Comandos em `negocio/recorte-e-cli.md`, `docs/etapa3/` e na skill `vade-mecum` | ~12 arquivos | portões verdes; sincronia e snapshot sem regravar; `python -m vademecum` deixa de existir | Opus | |
| 5 | Fronteira: `estudo/questoes/__init__.py` vazio e `tests/unit/test_fronteira.py` (via `ast`, falha em import cruzado entre `leis`, `questoes` e `vademecum`) | 2 arquivos | portões verdes; o teste falha se for injetado `import estudo.leis` em `vademecum` (conferido à mão, não versionado) | Sonnet | |
| 6 | Fechamento: README técnico (stack, mapa do código, Parâmetros: `--cov=estudo`, conferência manual), CLAUDE.md (comandos), PADRAO_OURO, ADR-002/006, `negocio/pipeline-e-perfis`, `processo/REGRESSAO.md`, `scripts/`; risca o item 24 e atualiza "Agora"; apaga esta spec | docs | `scripts/verificar_docs.py` passa; `grep -rn "python -m vademecum\|from vademecum" -- ':!*.pyc'` vazio | Sonnet | |

Notas por fase:
- **F1:** o `SCHEMA_VERSION` vai para `estudo.comum.contrato`, e `__version__` para
  `estudo/__init__.py`. `chave_de_texto` e os `id_*` são contrato, porque o `render` os usa.
- **F2:** o parser usa `LinhaFonte` (`parser.py:13`) e `normalizador.py:12` também. Ao mover,
  nada muda de lógica. Regex não é tocada.
- **F4:** é a única fase que muda o contrato (CLI) e por isso pede Opus. O `test_dados_versionados`
  chama `main` (`tests/regressao/test_dados_versionados.py:16`): passe os argumentos novos.
- **F4:** a pergunta do "Em aberto" não bloqueia esta fase. Se for decidida, entra numa fase
  própria depois da 5.

## Em aberto

- **Nome dos esquemas com "oj" e "vm".** O código valida `curadoria-vm/1` (`curadoria.py:16`), e
  os tópicos se chamam `topicos-oj/2` (em texto, `cli.py:66` e `recorte.py:82`). Não é concurso
  no código, só um nome. Renomear (ex.: `topicos/1`) obriga a migrar os dados do OJ, e isso muda
  o contrato. **Quem responde:** o operador. **Bloqueia:** nada; se a resposta for sim, vira a
  fase 5a.
- **`scripts/comparar_bases.py` e `verificar_docs.py`** ficam fora do pacote. A fase 6 confere se
  eles importam `vademecum`.
