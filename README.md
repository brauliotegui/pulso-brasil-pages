# Pulso Brasil 🇧🇷

**O pulso da economia e do humor do país.**
Acompanha a estabilidade econômica, o bem-estar social e o humor da população no Brasil, hoje e no passado.

*In English: Pulso Brasil tracks economic stability, social welfare and public mood in Brazil. Public text is in
Portuguese; code and technical notes are in English.*

> Situação: Fase 3 (painel) aprovada em 24/12/2026. Os pesos e as faixas são valores iniciais, ainda não validados.

**[Relatório mais recente](reports/stability.md) · [Comparação com o histórico](reports/history.md) · [Glossário](docs/glossary.md) · [Metodologia](docs/methodology.md)**

Cliente YouTube: [página do cliente](docs/client.md) · [privacidade](docs/privacy.md) · [termos de uso](docs/terms.md)

## O que responde

1. **Onde estamos?** A estabilidade e o humor social de hoje.
2. **Isso é normal?** Como o momento atual se compara com o histórico.
3. **Já aconteceu antes?** Períodos parecidos e o que veio depois.
4. **O que pode vir?** Previsões com margem de incerteza e histórico público de acertos e erros.

## Os dois índices

Os dois vão de 0 a 100 e nunca são misturados.

| Índice | Quanto maior | Feito com |
|---|---|---|
| Índice de Estabilidade e Bem-Estar (IEBE) | Mais estável | Estatísticas oficiais e pesquisas de confiança |
| Índice de Humor Social (IHS), ainda não calculado | Mais tranquilo | Buscas, manchetes e redes sociais |

## Etapas

- [x] Fase 0: plano e levantamento das fontes de dados
- [x] Fase 1: dados históricos e índice de estabilidade ([revisão, em inglês](docs/phase1_review.md))
- [x] Fase 2: bases de comparação e padrões do passado ([revisão, em inglês](docs/phase2_review.md))
- [x] Fase 3: painel ([revisão, em inglês](docs/phase3_review.md))
- [ ] Fase 4: índice de humor social
- [ ] Fase 5: previsões

## Como executar

Usa Python 3.11 ou mais recente, DuckDB, dbt e Streamlit.

```bash
python3.11 -m venv .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/pulso fetch    # baixa dados novos para data/raw
.venv/bin/pulso build    # refaz o banco de dados, o índice, os relatórios e o glossário
.venv/bin/pulso dashboard  # abre o painel no navegador
.venv/bin/pytest
```

O painel só pode ser acessado neste computador. Ele mostra os resultados do último `build` e avisa quando os dados
foram verificados há mais de 7 dias.

O comando `build` funciona sem internet, com os arquivos já salvos. Os textos públicos ficam em
`config/labels.yaml`. O roteiro do projeto está em [docs/kickoff_prompt.md](docs/kickoff_prompt.md) e as regras
para agentes de IA, em [AGENTS.md](AGENTS.md) (ambos em inglês).

## Dados e ética

As fontes são o Banco Central do Brasil, o IBGE, a FAO e, por meio do Ipeadata, a CNI e a CNC. Créditos e licenças estão
em [data/SOURCES.md](data/SOURCES.md) (em inglês).
Só publicamos dados sociais agregados. Não usamos grupos privados nem traçamos perfis de pessoas (LGPD).

## Aviso

Este é um projeto de pesquisa. As notas e previsões são experimentais e não são recomendação de investimento.
