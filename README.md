# INEMA Business Discovery

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![INEMA Business Discovery](guia/assets/banner.jpg)](https://inematds.github.io/inema-business-discovery/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O INEMA Business Discovery Ã© um programa aberto que lÃª as planilhas da sua empresa (vendas, clientes, propostas, despesas e operaÃ§Ã£o) e aponta oportunidades: clientes que pararam de comprar, despesas que subiram demais, retrabalho, vendas que poderiam acontecer. Serve para o dono ou gestor de uma pequena ou mÃ©dia empresa que quer decidir com prova, nÃ£o com palpite. Cada achado vem com a conta, o grau de confianÃ§a e um teste para confirmar. Para usar, basta Python 3 e as planilhas exportadas em CSV.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/inema-business-discovery/guia/**

**LaboratÃ³rio de descobertas para gestÃ£o de negÃ³cios.** Seis agentes investigam os dados da empresa, encontram oportunidades que o gestor ainda nÃ£o viu, propÃµem hipÃ³teses, planejam testes com grupo de controle, conferem as contas, tentam derrubar as prÃ³prias conclusÃµes e guardam o que foi aprendido.

> E se uma empresa tivesse uma equipe de pesquisadores de IA trabalhando 24 horas por dia, nÃ£o para responder perguntas do gestor, mas para descobrir continuamente como ela pode ganhar mais, gastar menos e operar melhor?


## Em 1 minuto

```bash
git clone https://github.com/inematds/inema-business-discovery
cd inema-business-discovery
python3 -m bd demo                       # empresa FICTÃCIA, ciclo completo
python3 -m bd servir --saida saida-demo  # painel em http://127.0.0.1:8765
```

SÃ³ precisa de Python 3.10+. Nenhuma dependÃªncia externa, nenhuma chave de API.

A demo reproduz o exemplo do documento de visÃ£o: **120 clientes inativos Ã— 20% de conversÃ£o Ã— ticket de R$ 3.500 = R$ 84.000 de receita potencial; Ã— margem de 30% = R$ 25.200 de contribuiÃ§Ã£o potencial.** Ã‰ um cenÃ¡rio ilustrativo, com dados inventados â€” nÃ£o Ã© resultado observado. O teste da demo tambÃ©m Ã© **simulado**.

## A equipe de agentes

| Agente | O que faz | No LOOP-R |
|---|---|---|
| **Investigador** | Varre as 5 frentes e acha padrÃµes, anomalias e oportunidades. SÃ³ cÃ¡lculo, sem modelo de linguagem. | Localizar |
| **Cientista** | Formula hipÃ³tese e intervenÃ§Ãµes; pÃµe 3 agentes para competir com estratÃ©gias diferentes. | Propor |
| **Experimentador** | Simula cenÃ¡rios (pessimista, base, otimista) e sorteia grupo de teste e grupo de controle. | Operar |
| **Auditor** | Refaz cada conta a partir das entradas, confere se os alvos existem e se hÃ¡ evidÃªncia. Reprova o que nÃ£o fecha. | (verificaÃ§Ã£o) |
| **CrÃ­tico** | Procura explicaÃ§Ãµes alternativas e sinais de nÃºmero inflado; baixa a confianÃ§a. | (verificaÃ§Ã£o) |
| **MemÃ³ria** | Guarda descobertas, decisÃµes (quem, quando) e liÃ§Ãµes. SÃ³ estratÃ©gia validada Ã© promovida. | ReforÃ§ar |

O **Validador** compara previsto Ã— medido usando o grupo de controle â€” LOOP-R: Observar.
Regra do LOOP-R: **quem faz nunca Ã© quem avalia.**

## As cinco frentes

| Frente | O que procura (nesta versÃ£o) |
|---|---|
| Receita perdida | clientes que pararam de comprar; propostas esquecidas no CRM |
| Despesas evitÃ¡veis | despesas recorrentes que subiram mais de 10%; dois fornecedores para a mesma coisa |
| Risco de abandono | clientes ativos demorando mais que o normal para voltar |
| IneficiÃªncias operacionais | etapa que concentra o retrabalho; gargalo de tempo |
| Oportunidades comerciais | produtos comprados juntos (venda casada); itens com margem muito baixa |

Cada descoberta sai com: origem dos dados, perÃ­odo, hipÃ³tese, evidÃªncias, conta reproduzÃ­vel, premissas, riscos, grau de confianÃ§a, custo, prioridade e prÃ³ximo passo.

## Agentes competindo, avaliador Ã s cegas

Para cada descoberta, trÃªs agentes propÃµem caminhos (ex.: **A RecuperaÃ§Ã£o** â€” contato personalizado; **B Oferta** â€” desconto segmentado; **C Relacionamento** â€” benefÃ­cio sem mexer no preÃ§o). O avaliador recebe as propostas embaralhadas como "Proposta 1, 2, 3", sem saber quem fez cada uma, e pontua pela contribuiÃ§Ã£o lÃ­quida com desconto de risco. A autoria sÃ³ Ã© revelada depois. Uma estratÃ©gia jÃ¡ validada nos testes ganha bÃ´nus nas prÃ³ximas rodadas.

## GovernanÃ§a: o humano aprova

Contato comercial, desconto, preÃ§o, contrato e mudanÃ§a de processo **sÃ³ andam com aprovaÃ§Ã£o de uma pessoa** (`python3 -m bd aprovar ID --por "Nome"` ou o botÃ£o do painel). Agente nÃ£o aprova: nomes como "agente" ou "ciclo" sÃ£o recusados. Sem aprovaÃ§Ã£o, o Validador se recusa a validar. Tudo fica na trilha de decisÃµes.

## Usar com os seus dados

Exporte planilhas do CRM, do financeiro e da operaÃ§Ã£o para uma pasta (`;` ou `,`, datas `aaaa-mm-dd` ou `dd/mm/aaaa`, valores `1.234,56` aceitos):

| Arquivo | Colunas |
|---|---|
| `vendas.csv` (obrigatÃ³rio) | venda_id, data, cliente_id, produto_id, quantidade, valor |
| `clientes.csv` | cliente_id, nome, segmento, cidade, desde |
| `produtos.csv` | produto_id, nome, categoria, preco, custo |
| `propostas.csv` | proposta_id, cliente_id, data, valor, status, ultimo_contato |
| `despesas.csv` | data, fornecedor, categoria, valor, recorrente, contrato_fim |
| `operacao.csv` | pedido_id, data, etapa, horas, retrabalho |

Arquivo que falta sÃ³ desliga a frente correspondente. Premissas (margem, conversÃµes, custo da hora) ficam num `config.json` na mesma pasta â€” veja `exemplos/empresa-ficticia/config.json` e `bd/config.py`.

## O processo, do inÃ­cio ao fim

ðŸ§  sessÃ£o com o gestor Â· âš™ï¸ script Â· ðŸ¤– agente/modelo

1. ðŸ§  **Exportar os dados** do CRM, financeiro e operaÃ§Ã£o para uma pasta (CSV). Sem integraÃ§Ã£o no primeiro piloto.
2. ðŸ§  **Escrever as premissas** no `config.json`: margem de contribuiÃ§Ã£o, conversÃµes esperadas, custo da hora.
3. âš™ï¸ **Rodar o ciclo**: `python3 -m bd analisar --dados minha-pasta --saida saida` â€” Investigador, Cientista, Experimentador, Auditor e CrÃ­tico rodam em sequÃªncia.
4. ðŸ¤– *(opcional)* **Narrativa**: com `--llm` e `"llm": {"provedor": "ollama"}` no config, um modelo local explica cada descoberta em portuguÃªs simples.
5. ðŸ§  **Ler o relatÃ³rio** (`saida/relatorio.html`) ou abrir o painel: `python3 -m bd servir --saida saida`.
6. ðŸ§  **Aprovar ou rejeitar** cada teste: `python3 -m bd aprovar RP-REATIVACAO --por "Seu Nome"`.
7. ðŸ§  **Executar o teste** com os grupos sorteados em `saida/planos/<ID>-grupos.csv` (sÃ³ o grupo "teste" recebe a aÃ§Ã£o).
8. ðŸ§  **Registrar o resultado** em CSV: `alvo_id, grupo, converteu, receita`.
9. âš™ï¸ **Validar**: `python3 -m bd validar RP-REATIVACAO --resultados resultado.csv --saida saida` â€” calcula a contribuiÃ§Ã£o incremental, o p-valor e a precisÃ£o da previsÃ£o.
10. âš™ï¸ **ReforÃ§ar**: estratÃ©gia que passou (p < 0,05 e lucro incremental) vira liÃ§Ã£o promovida e ganha peso no prÃ³ximo ciclo; o resto fica registrado como descartado.
11. âš™ï¸ **Repetir** toda semana com dados novos (cron, systemd ou n8n â€” `n8n/business-discovery.json`). DecisÃµes humanas anteriores sÃ£o preservadas.

## MÃ©tricas para provar resultado

`python3 -m bd memoria --saida saida` mostra: oportunidades validadas, impacto incremental medido, precisÃ£o das hipÃ³teses (previsto Ã— realizado), testes concluÃ­dos e descobertas por estado.

## Modelo de linguagem: opcional e local

O motor (contas, auditoria, estatÃ­stica) **nÃ£o usa modelo nenhum**. O modelo sÃ³ escreve a explicaÃ§Ã£o para o gestor. Provedores: `nenhum` (padrÃ£o), `ollama` (local), `claude-cli` (`claude -p` pela sua assinatura) e `codex-cli` (`codex exec` pela sua assinatura). Nenhum lÃª chave de API, e o texto enviado leva sÃ³ nÃºmeros agregados â€” nenhum nome de cliente sai da mÃ¡quina.

## Arquitetura e prÃ³ximos passos

Hoje: Python puro + SQLite + HTML. Caminho previsto no documento de visÃ£o (detalhes em [docs/ARQUITETURA.md](docs/ARQUITETURA.md)):

- **Supabase**: `schema.sql` jÃ¡ traz as tabelas para guardar histÃ³rico em Postgres.
- **n8n**: fluxo de exemplo em `n8n/` roda o ciclo toda semana e avisa quem precisa aprovar.
- **Next.js**: painel web multiusuÃ¡rio sobre o mesmo `descobertas.json`.
- **Fase 2**: custos, margens e operaÃ§Ãµes com conectores diretos.
- **Fase 3**: aprendizado entre empresas, sÃ³ com dados agregados e anonimizados, base legal, contrato e LGPD.

## Testes

```bash
python3 -m pytest -q   # 22 testes: contas do documento, auditoria, portÃ£o humano, avaliaÃ§Ã£o Ã s cegas, validaÃ§Ã£o
```

## LicenÃ§a

MIT. Dados de exemplo inteiramente fictÃ­cios.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>