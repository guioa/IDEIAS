# Fábrica de SaaS para PMEs brasileiras
### Dossiê de oportunidades, validação e planos de construção

> Pesquisa produzida em dezembro de 2026 para um fundador solo, full-stack, bootstrap,
> com janela de MVP de 2 a 4 semanas por produto e modelo de receita recorrente (SaaS).

---

## O que tem aqui

Este dossiê responde a três perguntas:

1. **Quais softwares valem a pena ser construídos e vendidos para PMEs brasileiras hoje?**
   → 104 ideias catalogadas, pontuadas e classificadas.
2. **Quais 15 eu construiria primeiro, e por quê?**
   → ranking com matriz de score, tese de portfólio e sequência de ondas.
3. **Como construir, precificar, validar e vender cada um?**
   → 15 planos completos (MVP de 4 semanas, stack, modelo de dados, GTM, riscos, unit economics).

Além disso, o dossiê traz a **infraestrutura compartilhada** que permite lançar um produto novo
a cada 6–10 semanas sem reconstruir autenticação, cobrança, WhatsApp, multi-tenant e portal do cliente.

---

## Como navegar

| Documento | Para que serve |
|---|---|
| [`docs/00-metodologia.md`](docs/00-metodologia.md) | Critérios, filtros de exclusão, modelo de score e processo de validação |
| [`docs/01-mapa-de-oportunidades.md`](docs/01-mapa-de-oportunidades.md) | Cenário de mercado, teses, onde jogar e onde não jogar |
| [`docs/02-catalogo-104-ideias.md`](docs/02-catalogo-104-ideias.md) | Catálogo completo com ICP, dor, cunha, preço, concorrência e score |
| [`docs/03-ranking-top15.md`](docs/03-ranking-top15.md) | Matriz dos 15 melhores, justificativa e sequência de lançamento |
| [`docs/04-fabrica-de-saas.md`](docs/04-fabrica-de-saas.md) | Plataforma compartilhada: stack, multi-tenant, billing, WhatsApp, IA, LGPD |
| [`docs/05-playbook-validacao-e-gtm.md`](docs/05-playbook-validacao-e-gtm.md) | Validação em 7 dias, script de venda, canais, métricas, primeiros 10 clientes |
| [`docs/06-modelo-financeiro.md`](docs/06-modelo-financeiro.md) | Unit economics, cenários, break-even, caixa e impostos |
| [`planos/`](planos/) | 15 planos de produto, um por arquivo |

---

## Os 15 escolhidos (resumo)

| # | Produto | Nicho | Preço-alvo/mês | Score |
|---|---|---|---|---|
| 01 | EstéticaOS | Clínicas de estética e harmonização | R$ 297–697 | 86 |
| 02 | FisioFlow | Clínicas de fisioterapia e reabilitação | R$ 249–599 | 85 |
| 03 | ContadorHub | Escritórios de contabilidade | R$ 399–1.290 | 84 |
| 04 | AutoEscola Pro | CFCs / autoescolas | R$ 449–899 | 83 |
| 05 | RotaKids | Transporte escolar | R$ 149–349 | 83 |
| 06 | HomeCareOS | Empresas de home care | R$ 399–999 | 82 |
| 07 | RepCRM | Representantes comerciais | R$ 149–399 | 81 |
| 08 | ObraDiária | Pequenas construtoras e engenheiros | R$ 299–699 | 81 |
| 09 | EventoPro | Buffets, cerimonialistas e espaços | R$ 249–599 | 80 |
| 10 | OticaOS | Óticas independentes | R$ 299–599 | 80 |
| 11 | TechFix | Assistência técnica de eletrônicos | R$ 99–249 | 79 |
| 12 | DespachaPro | Despachantes veiculares | R$ 349–799 | 79 |
| 13 | MarcenariaPro | Marcenarias e móveis sob medida | R$ 349–699 | 78 |
| 14 | EscolinhaPro | Escolinhas esportivas e clubes de base | R$ 199–449 | 78 |
| 15 | PróteseLab | Laboratórios de prótese dentária | R$ 399–899 | 77 |

> Score de 0 a 100. Metodologia e pesos em [`docs/00-metodologia.md`](docs/00-metodologia.md).

---

## A tese em cinco linhas

1. **Vertical vence horizontal.** Produto feito para um setor tem CAC menor, churn menor e preço maior.
2. **WhatsApp é o sistema operacional da PME brasileira.** Quem resolve o fluxo dentro do WhatsApp vende mais fácil.
3. **Pix + cobrança recorrente é a alavanca de retenção.** Quem cobra pelo cliente não é demitido.
4. **IA só entra onde reduz trabalho operacional** (recepção, transcrição, orçamento, cobrança), não como enfeite.
5. **A fábrica importa mais que o produto.** Um boilerplate multi-tenant + billing + WhatsApp permite lançar 6–8 produtos por ano.

---

## Números-chave do mercado

- **6+ milhões** de PMEs no Brasil; menos de **5%** usam SaaS (Sebrae / Inforchannel).
- **76%** das PMEs não têm nenhum sistema de gestão; **61%** dos informatizados usam planilha (Sebrae/Gartner).
- **90%** dos que usam planilha ou papel pretendem investir em sistema.
- Mercado brasileiro de software crescendo **~9,5% ao ano** (ABES/IDC 2025); adoção SaaS em PMEs projetada em **20%+ ao ano**.
- SaaS vertical no Brasil: churn **< 3,5%**, NRR **> 120%**, múltiplos de **7–10x ARR** em transações recentes.
- Referências de preço validadas nesta pesquisa: oficina R$ 39–499; veterinária R$ 39–979; pet shop R$ 29–220; nutrição R$ 34–140; escola de música R$ 69–199; TMS pequeno R$ 129–1.800; contabilidade e saúde em faixas superiores.

---

## Próximo passo recomendado

1. Ler `docs/03-ranking-top15.md` e escolher **um** produto da Onda 1.
2. Rodar o protocolo de validação de 7 dias (`docs/05-playbook-validacao-e-gtm.md`) antes de escrever código.
3. Se houver sinal (10+ conversas qualificadas, 3+ cartas de intenção), construir o MVP de 4 semanas do plano correspondente.
4. Usar a fábrica (`docs/04-fabrica-de-saas.md`) para que o segundo produto leve 2 semanas, não 4.

> Regra de ouro: **um produto por vez até R$ 10k MRR**. Portfólio é consequência de fábrica, não desculpa para dispersão.
