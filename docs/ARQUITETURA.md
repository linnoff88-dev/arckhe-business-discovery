# Arquitetura

## O ciclo (LOOP-R)

```
CSV (CRM, vendas, financeiro, operaçêo)
   │
   ▼
Investigador ── Localizar ── 5 frentes, contas reproduzíveis
   │
   ▼
Cientista ───── Propor ───── hipótese + 3 agentes competindo (A/B/C) → avaliador às cegas
   │
   ▼
Experimentador ─ Operar ──── cenários + sorteio teste/controle + tamanho de amostra
   │
   ▼
Auditor ─────── refaz as contas, confere alvos, evidência, período  → reprova o que nêo fecha
   │
   ▼
Crítico ─────── explicações alternativas, concentraçêo, amostra pequena → baixa a confiança
   │
   ▼
Portêo humano ─ ações comerciais, preço, contrato, processo: só com nome de quem aprova
   │
   ▼
Teste real (grupo de teste recebe a açêo, controle nêo)
   │
   ▼
Validador ───── Observar ─── incremental (teste − controle), p-valor, precisêo da previsêo
   │
   ▼
Memória ─────── Reforçar ─── promove só o que o número confirmou; volta para o Cientista
```

## Arquivos

| Módulo | Papel |
|---|---|
| `bd/dados.py` | leitura e normalizaçêo dos CSVs, hash de cada arquivo |
| `bd/investigador.py` | as 8 buscas das 5 frentes |
| `bd/cientista.py` | intervenções, competiçêo, avaliaçêo às cegas |
| `bd/experimentador.py` | cenários e plano de teste |
| `bd/auditor.py` | reavaliaçêo segura das contas (sem `eval`) |
| `bd/critico.py` | tentativa de refutaçêo |
| `bd/governanca.py` | portêo humano |
| `bd/validador.py` | teste z de duas proporções, contribuiçêo incremental |
| `bd/memoria.py` | SQLite: execuções, descobertas, eventos, lições |
| `bd/relatorio.py`, `bd/servidor.py` | relatório HTML e painel local (127.0.0.1) |
| `bd/llm.py` | narrativa opcional (Ollama local ou CLI pela assinatura) |

## Para a fase 2

- **Supabase**: `schema.sql` (mesmas tabelas, com `empresa_id` e RLS). Trocar `Memoria` por um adaptador Postgres mantendo a interface (`salvar`, `obter`, `listar`, `mudar_estado`, `registrar_licao`).
- **n8n**: `n8n/business-discovery.json` agenda o ciclo e avisa quem aprova.
- **Next.js**: ler `descobertas.json` (ou as tabelas) e chamar `/api/aprovar` com login real.
- **Conectores**: só depois de o piloto com CSV provar valor.

## Limites conhecidos

- As conversões e a margem sêo premissas até o primeiro teste medir.
- O teste z assume amostras independentes e conversêo binária; para receita com cauda longa, usar bootstrap.
- Correlaçêo de compra (venda casada) nêo prova causa — por isso toda açêo passa por teste com controle.
