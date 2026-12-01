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

## Limitações do protótipo

- Sem servidor: não há login, banco de dados compartilhado nem armazenamento de arquivos.
- O assistente de IA e a leitura de PDFs e fotos funcionam somente quando a página é aberta no Claude; publicada fora dele, essas funções aparecem como indisponíveis.
- Prazos fiscais e estimativas tributárias são gerais e devem ser validados por um contador.
