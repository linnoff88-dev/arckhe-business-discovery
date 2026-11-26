ï»¿# INEMA Business Discovery

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![INEMA Business Discovery](guia/assets/banner.jpg)](https://inematds.github.io/inema-business-discovery/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O INEMA Business Discovery êÂ© um programa aberto que lêÂª as planilhas da sua empresa (vendas, clientes, propostas, despesas e operaêÂ§êÂ£o) e aponta oportunidades: clientes que pararam de comprar, despesas que subiram demais, retrabalho, vendas que poderiam acontecer. Serve para o dono ou gestor de uma pequena ou mêÂ©dia empresa que quer decidir com prova, nêÂ£o com palpite. Cada achado vem com a conta, o grau de confianêÂ§a e um teste para confirmar. Para usar, basta Python 3 e as planilhas exportadas em CSV.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/inema-business-discovery/guia/**

**LaboratêÂ³rio de descobertas para gestêÂ£o de negêÂ³cios.** Seis agentes investigam os dados da empresa, encontram oportunidades que o gestor ainda nêÂ£o viu, propêÂµem hipêÂ³teses, planejam testes com grupo de controle, conferem as contas, tentam derrubar as prêÂ³prias conclusêÂµes e guardam o que foi aprendido.

> E se uma empresa tivesse uma equipe de pesquisadores de IA trabalhando 24 horas por dia, nêÂ£o para responder perguntas do gestor, mas para descobrir continuamente como ela pode ganhar mais, gastar menos e operar melhor?


## Em 1 minuto

```bash
git clone https://github.com/inematds/inema-business-discovery
cd inema-business-discovery
python3 -m bd demo                       # empresa FICTêÂCIA, ciclo completo
python3 -m bd servir --saida saida-demo  # painel em http://127.0.0.1:8765
```

SêÂ³ precisa de Python 3.10+. Nenhuma dependêÂªncia externa, nenhuma chave de API.

A demo reproduz o exemplo do documento de visêÂ£o: **120 clientes inativos êâ 20% de conversêÂ£o êâ ticket de R$ 3.500 = R$ 84.000 de receita potencial; êâ margem de 30% = R$ 25.200 de contribuiêÂ§êÂ£o potencial.** êâ° um cenêÂ¡rio ilustrativo, com dados inventados ê¢â¬â nêÂ£o êÂ© resultado observado. O teste da demo tambêÂ©m êÂ© **simulado**.

## A equipe de agentes

| Agente | O que faz | No LOOP-R |
|---|---|---|
| **Investigador** | Varre as 5 frentes e acha padrêÂµes, anomalias e oportunidades. SêÂ³ cêÂ¡lculo, sem modelo de linguagem. | Localizar |
| **Cientista** | Formula hipêÂ³tese e intervenêÂ§êÂµes; pêÂµe 3 agentes para competir com estratêÂ©gias diferentes. | Propor |
| **Experimentador** | Simula cenêÂ¡rios (pessimista, base, otimista) e sorteia grupo de teste e grupo de controle. | Operar |
| **Auditor** | Refaz cada conta a partir das entradas, confere se os alvos existem e se hêÂ¡ evidêÂªncia. Reprova o que nêÂ£o fecha. | (verificaêÂ§êÂ£o) |
| **CrêÂ­tico** | Procura explicaêÂ§êÂµes alternativas e sinais de nêÂºmero inflado; baixa a confianêÂ§a. | (verificaêÂ§êÂ£o) |
| **MemêÂ³ria** | Guarda descobertas, decisêÂµes (quem, quando) e liêÂ§êÂµes. SêÂ³ estratêÂ©gia validada êÂ© promovida. | ReforêÂ§ar |

O **Validador** compara previsto êâ medido usando o grupo de controle ê¢â¬â LOOP-R: Observar.
Regra do LOOP-R: **quem faz nunca êÂ© quem avalia.**

## As cinco frentes

| Frente | O que procura (nesta versêÂ£o) |
|---|---|
| Receita perdida | clientes que pararam de comprar; propostas esquecidas no CRM |
| Despesas evitêÂ¡veis | despesas recorrentes que subiram mais de 10%; dois fornecedores para a mesma coisa |
| Risco de abandono | clientes ativos demorando mais que o normal para voltar |
| IneficiêÂªncias operacionais | etapa que concentra o retrabalho; gargalo de tempo |
| Oportunidades comerciais | produtos comprados juntos (venda casada); itens com margem muito baixa |

Cada descoberta sai com: origem dos dados, perêÂ­odo, hipêÂ³tese, evidêÂªncias, conta reproduzêÂ­vel, premissas, riscos, grau de confianêÂ§a, custo, prioridade e prêÂ³ximo passo.

## Agentes competindo, avaliador êÂ s cegas

Para cada descoberta, trêÂªs agentes propêÂµem caminhos (ex.: **A RecuperaêÂ§êÂ£o** ê¢â¬â contato personalizado; **B Oferta** ê¢â¬â desconto segmentado; **C Relacionamento** ê¢â¬â benefêÂ­cio sem mexer no preêÂ§o). O avaliador recebe as propostas embaralhadas como "Proposta 1, 2, 3", sem saber quem fez cada uma, e pontua pela contribuiêÂ§êÂ£o lêÂ­quida com desconto de risco. A autoria sêÂ³ êÂ© revelada depois. Uma estratêÂ©gia jêÂ¡ validada nos testes ganha bêÂ´nus nas prêÂ³ximas rodadas.

## GovernanêÂ§a: o humano aprova

Contato comercial, desconto, preêÂ§o, contrato e mudanêÂ§a de processo **sêÂ³ andam com aprovaêÂ§êÂ£o de uma pessoa** (`python3 -m bd aprovar ID --por "Nome"` ou o botêÂ£o do painel). Agente nêÂ£o aprova: nomes como "agente" ou "ciclo" sêÂ£o recusados. Sem aprovaêÂ§êÂ£o, o Validador se recusa a validar. Tudo fica na trilha de decisêÂµes.

## Usar com os seus dados

Exporte planilhas do CRM, do financeiro e da operaêÂ§êÂ£o para uma pasta (`;` ou `,`, datas `aaaa-mm-dd` ou `dd/mm/aaaa`, valores `1.234,56` aceitos):

| Arquivo | Colunas |
|---|---|
| `vendas.csv` (obrigatêÂ³rio) | venda_id, data, cliente_id, produto_id, quantidade, valor |
| `clientes.csv` | cliente_id, nome, segmento, cidade, desde |
| `produtos.csv` | produto_id, nome, categoria, preco, custo |
| `propostas.csv` | proposta_id, cliente_id, data, valor, status, ultimo_contato |
| `despesas.csv` | data, fornecedor, categoria, valor, recorrente, contrato_fim |
| `operacao.csv` | pedido_id, data, etapa, horas, retrabalho |

Arquivo que falta sêÂ³ desliga a frente correspondente. Premissas (margem, conversêÂµes, custo da hora) ficam num `config.json` na mesma pasta ê¢â¬â veja `exemplos/empresa-ficticia/config.json` e `bd/config.py`.

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  sessêÂ£o com o gestor êÂ· ê¢Å¡â¢ê¯Â¸Â script êÂ· ê°Å¸Â¤â agente/modelo

1. ê°Å¸Â§Â  **Exportar os dados** do CRM, financeiro e operaêÂ§êÂ£o para uma pasta (CSV). Sem integraêÂ§êÂ£o no primeiro piloto.
2. ê°Å¸Â§Â  **Escrever as premissas** no `config.json`: margem de contribuiêÂ§êÂ£o, conversêÂµes esperadas, custo da hora.
3. ê¢Å¡â¢ê¯Â¸Â **Rodar o ciclo**: `python3 -m bd analisar --dados minha-pasta --saida saida` ê¢â¬â Investigador, Cientista, Experimentador, Auditor e CrêÂ­tico rodam em sequêÂªncia.
4. ê°Å¸Â¤â *(opcional)* **Narrativa**: com `--llm` e `"llm": {"provedor": "ollama"}` no config, um modelo local explica cada descoberta em portuguêÂªs simples.
5. ê°Å¸Â§Â  **Ler o relatêÂ³rio** (`saida/relatorio.html`) ou abrir o painel: `python3 -m bd servir --saida saida`.
6. ê°Å¸Â§Â  **Aprovar ou rejeitar** cada teste: `python3 -m bd aprovar RP-REATIVACAO --por "Seu Nome"`.
7. ê°Å¸Â§Â  **Executar o teste** com os grupos sorteados em `saida/planos/<ID>-grupos.csv` (sêÂ³ o grupo "teste" recebe a aêÂ§êÂ£o).
8. ê°Å¸Â§Â  **Registrar o resultado** em CSV: `alvo_id, grupo, converteu, receita`.
9. ê¢Å¡â¢ê¯Â¸Â **Validar**: `python3 -m bd validar RP-REATIVACAO --resultados resultado.csv --saida saida` ê¢â¬â calcula a contribuiêÂ§êÂ£o incremental, o p-valor e a precisêÂ£o da previsêÂ£o.
10. ê¢Å¡â¢ê¯Â¸Â **ReforêÂ§ar**: estratêÂ©gia que passou (p < 0,05 e lucro incremental) vira liêÂ§êÂ£o promovida e ganha peso no prêÂ³ximo ciclo; o resto fica registrado como descartado.
11. ê¢Å¡â¢ê¯Â¸Â **Repetir** toda semana com dados novos (cron, systemd ou n8n ê¢â¬â `n8n/business-discovery.json`). DecisêÂµes humanas anteriores sêÂ£o preservadas.

## MêÂ©tricas para provar resultado

`python3 -m bd memoria --saida saida` mostra: oportunidades validadas, impacto incremental medido, precisêÂ£o das hipêÂ³teses (previsto êâ realizado), testes concluêÂ­dos e descobertas por estado.

## Modelo de linguagem: opcional e local

O motor (contas, auditoria, estatêÂ­stica) **nêÂ£o usa modelo nenhum**. O modelo sêÂ³ escreve a explicaêÂ§êÂ£o para o gestor. Provedores: `nenhum` (padrêÂ£o), `ollama` (local), `claude-cli` (`claude -p` pela sua assinatura) e `codex-cli` (`codex exec` pela sua assinatura). Nenhum lêÂª chave de API, e o texto enviado leva sêÂ³ nêÂºmeros agregados ê¢â¬â nenhum nome de cliente sai da mêÂ¡quina.

## Arquitetura e prêÂ³ximos passos

Hoje: Python puro + SQLite + HTML. Caminho previsto no documento de visêÂ£o (detalhes em [docs/ARQUITETURA.md](docs/ARQUITETURA.md)):

- **Supabase**: `schema.sql` jêÂ¡ traz as tabelas para guardar histêÂ³rico em Postgres.
- **n8n**: fluxo de exemplo em `n8n/` roda o ciclo toda semana e avisa quem precisa aprovar.
- **Next.js**: painel web multiusuêÂ¡rio sobre o mesmo `descobertas.json`.
- **Fase 2**: custos, margens e operaêÂ§êÂµes com conectores diretos.
- **Fase 3**: aprendizado entre empresas, sêÂ³ com dados agregados e anonimizados, base legal, contrato e LGPD.

## Testes

```bash
python3 -m pytest -q   # 22 testes: contas do documento, auditoria, portêÂ£o humano, avaliaêÂ§êÂ£o êÂ s cegas, validaêÂ§êÂ£o
```

## LicenêÂ§a

MIT. Dados de exemplo inteiramente fictêÂ­cios.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>