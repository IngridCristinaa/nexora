# NEXORA

**Conexão entre dados e decisões.** Plataforma de gestão financeira e contábil para empresas: DRE, fluxo de caixa, planejamento, contas a pagar e a receber, documentos e relatórios.

> Protótipo funcional. Abre com uma empresa de exemplo (padaria fictícia com duas lojas). Os dados ficam salvos apenas no navegador de quem usa.

## Módulos

| Módulo | O que faz |
|---|---|
| Visão geral | KPIs, pontos de atenção, agenda e 10 indicadores com fórmula e fonte |
| Financeiro | Contas a pagar e a receber, baixas, inadimplência |
| DRE | DRE gerencial mensal e comparativa (meses, anos, unidades) |
| Fluxo de caixa | Realizado, previsto (títulos) e projetado (premissas) |
| Planejamento | Orçamento mensal e anual, metas, simulador de cenários |
| Custos e despesas | Fixos, variáveis e diretos; centros de resultado |
| Contabilidade | Lançamentos, plano de contas configurável, balancete |
| Fiscal | Obrigações por regime, comparação de regimes |
| Documentos | Importação de OFX, CSV, Excel, XML de NF-e e NFS-e, com conferência |
| Relatórios | Exportação em PDF, Excel e CSV |
| Inteligência artificial | Assistente com ferramentas sobre os dados (somente leitura) |
| Configurações | Cadastro, filiais, auditoria, backup |

## Como rodar

É um único arquivo estático. Abra `index.html` no navegador ou publique com GitHub Pages.

## Assistente NEXORA AI

Três motores, escolhidos em **Inteligência artificial › Motor do assistente**:

| Motor | Como funciona | Custo |
|---|---|---|
| Modo analítico | Sem IA. Entende pedidos de DRE, comparação, despesas, previsão de caixa, simulação, documentos pendentes e análise aos sócios, e responde com os dados e a base de cálculo. | Gratuito |
| Claude com sua chave da API | Perguntas livres em linguagem natural e leitura de PDFs e fotos, usando a biblioteca oficial da Anthropic (`vendor/anthropic-sdk-1.9.0.mjs`) e o modelo `claude-opus-5-5`. A chave fica no navegador do usuário. | Cobrado na conta da chave |
| Claude no app | Quando a página é aberta dentro do Claude. | Conta do Claude |

Em todos os modos o assistente só lê dados: usa as ferramentas `get_financial_summary`, `generate_dre`, `compare_periods`, `analyze_expenses`, `forecast_cashflow`, `simulate_budget`, `list_pending_documents` e `generate_management_report`.

> Em produção, a chave da API deve ficar em um servidor (por exemplo, uma função no Supabase ou Netlify), e não no navegador.

## Limitações do protótipo

- Sem servidor: não há login, banco de dados compartilhado nem armazenamento de arquivos.
- Sem login: os dados ficam no navegador de cada pessoa.
- Prazos fiscais e estimativas tributárias são gerais e devem ser validados por um contador.
