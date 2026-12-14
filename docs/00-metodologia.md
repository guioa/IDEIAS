# 00 — Metodologia: como as 104 ideias foram filtradas, pontuadas e validadas

## 1. Objetivo do dossiê

Encontrar produtos de software que possam ser **construídos por uma pessoa em 2–4 semanas**,
**vendidos para PMEs brasileiras** por assinatura e **operados sem equipe** nos primeiros 12 meses.

O dossiê não é uma lista de desejos. Cada ideia passou por três filtros:

1. **Filtro de realidade operacional** (dá para construir e suportar sozinho?)
2. **Filtro de mercado** (existe gente suficiente com dor e dinheiro?)
3. **Filtro de distribuição** (existe um canal que um solo consegue acionar?)

---

## 2. Perfil do operador (restrições assumidas)

| Dimensão | Premissa |
|---|---|
| Time | 1 fundador full-stack + IA como par |
| Tempo | 20–40 h/semana |
| Capital | Bootstrap, < R$ 5.000 de caixa por produto |
| Janela de MVP | 2–4 semanas até o primeiro cliente pagante |
| Modelo | SaaS recorrente, mensal/anual, cartão + Pix |
| Suporte | WhatsApp e e-mail, 1 pessoa, horário comercial |
| Vendas | Founder-led: outbound, comunidades, parcerias, SEO local |
| Escala | 50–300 clientes por produto antes de contratar |

---

## 3. Filtros de exclusão (o que foi descartado de saída)

Ideias foram eliminadas do catálogo — ou receberam penalidade forte — quando dependiam de:

| Exclusão | Por quê |
|---|---|
| **Emissão fiscal própria (NF-e, NFC-e, CT-e, MDF-e)** | Complexidade regulatória, homologações estaduais, suporte infinito. Solo não sobrevive. Integrar provedor (Focus NFe, eNotas, PlugNotas) é aceitável. |
| **Integração profunda com sistemas de governo** | Siscomex, DETRAN, CNJ, eSocial: ciclos longos, credenciais, quebras constantes. Só como camada de apoio, nunca núcleo. |
| **Venda enterprise / licitação** | Ciclo de 3–12 meses, exige equipe e jurídico. |
| **Mercado endereçável < 5.000 empresas** | Não sustenta 100 clientes sem dominar 2% do mercado. |
| **Ticket < R$ 79/mês sem volume** | CAC não fecha com venda humana. |
| **Hardware, campo, logística física** | Capital intensivo. |
| **Marketplace de dois lados** | Problema do ovo e da galinha; solo não tem fôlego. |
| **Produto horizontal de CRM/ERP genérico** | Concorrência de gigantes e guerra de preço. |
| **Dependência de uma única plataforma (Instagram, Shopify)** | Risco de plataforma. |

> **Regra do fiscal:** o produto pode *integrar* NFS-e/NF-e via API de terceiros como módulo opcional.
> O produto **não** emite documento fiscal por conta própria no MVP.

---

## 4. Modelo de score (0–100)

Cada ideia recebeu cinco notas de 0 a 10, com pesos diferentes, menos penalidades.

| Critério | Peso | O que mede | Nota 10 significa |
|---|---|---|---|
| **Dor** | 25% | Frequência, urgência e custo do problema | Perde dinheiro toda semana; resolve no WhatsApp/planilha hoje |
| **Ticket** | 20% | Disposição a pagar e tamanho do bolso | R$ 400+/mês sem dor financeira |
| **Aquisição** | 20% | Facilidade de achar e convencer o comprador | Dá para listar 1.000 leads e ligar hoje |
| **Viabilidade** | 20% | Cabe em 4 semanas de MVP solo? | CRUD + agenda + cobrança, sem integração crítica |
| **Retenção** | 15% | Custo de troca e uso diário | Dados e rotina ficam dentro do produto |

### Fórmula

```
Score = (Dor × 0,25 + Ticket × 0,20 + Aquisição × 0,20 + Viabilidade × 0,20 + Retenção × 0,15) × 10
        − Penalidades
```

### Penalidades aplicadas

| Penalidade | Valor |
|---|---|
| Regulação pesada (saúde com prontuário auditável, cartório, aduana) | −2 a −5 |
| Dependência de integração governamental no núcleo | −5 |
| Concorrência muito consolidada com preço agressivo | −3 a −6 |
| Sazonalidade forte | −2 |
| Comprador sem cultura digital (exige implantação presencial) | −2 |

### Interpretação

| Faixa | Leitura |
|---|---|
| 80–100 | Construir agora; sinal forte de mercado e encaixe com o operador |
| 70–79 | Boa aposta; exige cunha bem definida |
| 60–69 | Só com vantagem de acesso ou parceria |
| < 60 | Não construir sozinho |

---

## 5. Como o catálogo foi construído

1. **Levantamento aberto:** listas de micro-SaaS, relatórios de vertical SaaS, comunidades brasileiras de founders, fóruns de nicho, anúncios de emprego e reclamações públicas.
2. **Deduplicação por ICP:** ideias que atendiam o mesmo comprador foram fundidas (ex.: "CRM para clínica" e "agenda para clínica" viraram um produto).
3. **Pesquisa de concorrência e preço:** para os finalistas, foram verificados players reais e faixas de preço públicas (ver fontes no doc 01 e nos planos).
4. **Corte por exclusão:** aplicação dos filtros da seção 3.
5. **Score:** notas atribuídas com base em evidência (preço praticado, número de players, intensidade de reclamações), não em entusiasmo.
6. **Seleção dos 15:** top 15 por score, ajustado por **diversificação de risco** (não fazer 15 produtos de saúde) e **sequência de aprendizado** (produtos simples primeiro para calibrar a fábrica).

---

## 6. Protocolo de validação (resumo)

Nenhum produto deve ser construído antes de **10 conversas qualificadas** e **3 sinais de compra**.
O protocolo completo está em `05-playbook-validacao-e-gtm.md`; a versão curta:

| Dia | Ação | Critério de sucesso |
|---|---|---|
| 1 | Lista de 100 leads do nicho (Google Maps, Instagram, associações) | 100 contatos com telefone/WhatsApp |
| 2 | Landing page de 1 página + formulário + botão de WhatsApp | No ar em 3 horas |
| 3–4 | 30 abordagens (WhatsApp/telefone), 10 conversas | 10 conversas de 15 min |
| 5 | 5 demos do protótipo (Figma ou telas estáticas) | 5 reações claras |
| 6 | Oferta de pré-venda com desconto de fundador | 3 cartas de intenção ou 1 pagamento |
| 7 | Decisão go/no-go | GO se ≥ 3 sinais fortes; NO-GO se < 1 |

**Sinais fortes:** pediu para começar antes do fim do MVP; ofereceu pagar antecipado; deu acesso a dados/planilha; apresentou você a outro cliente do nicho.

**Sinais fracos:** "interessante", "me manda depois", "quanto custa?" sem próxima ação.

---

## 7. Como usar os planos

Cada plano em `planos/` segue a mesma estrutura:

1. Resumo executivo e one-liner
2. Problema e evidências
3. ICP e segmentação
4. Mercado, concorrência e por que agora
5. Proposta de valor e posicionamento
6. Escopo do MVP (4 semanas) — dentro e fora
7. Modelo de dados
8. Stack e arquitetura
9. Roadmap pós-MVP
10. Precificação
11. Go-to-market
12. Validação e critérios go/no-go
13. Métricas e unit economics
14. Riscos e mitigação
15. Cronograma semana a semana
16. Primeiros 10 clientes

> **Aviso de honestidade:** quase todo nicho "sem software" já tem 3–10 players.
> A vantagem não é ser o primeiro; é ser **10x mais simples, mais barato e mais próximo do WhatsApp**
> do que o incumbente, e ter um canal de aquisição que o incumbente não usa.
