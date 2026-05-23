# AthleTech — Business Scorecard (Resumo Executivo)

| Campo | Valor |
|-------|-------|
| **Produto** | Sistema de gestão de academia (fitness) |
| **Stack** | Django 5 + DRF + JWT + PostgreSQL + HTML/JS |
| **Data** | 23/05/2026 |
| **Tipo de auditoria** | Read-only — código + documentação |

---

## Veredito em 30 segundos

**Não é “apenas um CRUD de academia”.** É um **MVP vertical acima da média** (treinos, pagamentos, torneios, 3 portais) com **potencial real de virar SaaS fitness** — mas **ainda não é** startup investível nem enterprise-ready. Hoje opera como **software single-tenant** (1 academia por instância).

```
Hobby ──► MVP ──► SaaS Inicial ──► SaaS B2B ──► Enterprise
              ▲
         VOCÊ ESTÁ AQUI
```

---

## Score Final

| Categoria | Nota (0–100) |
|-----------|:------------:|
| Arquitetura | **54** |
| Segurança | **38** |
| LGPD | **20** |
| UX/UI | **60** |
| Escalabilidade | **36** |
| Monetização | **42** |
| Produto (vertical fitness) | **62** |
| Potencial B2B SaaS | **38** |
| DevOps | **50** |
| Enterprise Readiness | **30** |
| **MATURIDADE GERAL** | **48** |

**Classificação:** MVP avançado / SaaS inicial (single-tenant)  
**Chance comercial (12 meses):** 35–50% para academias pequenas | <15% para redes/franquias sem multi-tenant

---

## O que é (vs. o que não é)

| É | Não é |
|---|-------|
| Gestão aluno + professor + admin | ERP fitness completo (Tecnofit/Evo) |
| Cobrança aluno via Mercado Pago | Billing SaaS (cobrar academias) |
| API REST + portais web | App nativo iOS/Android |
| Torneios internos (diferencial) | Catraca / controle de acesso físico |
| Deploy Railway/Docker | Multi-unidade / multi-tenant |

---

## Pontos Fortes (top 5)

| # | Ponto | Impacto |
|---|-------|---------|
| 1 | **Módulo de torneios** (chaves, fases, resultados) | Diferencial raro — retenção e engajamento |
| 2 | **Fluxo plano → pagamento → matrícula** automatizado | Reduz trabalho manual da recepção |
| 3 | **3 personas** (aluno/professor/admin) com RBAC básico | Operação multiperfil real |
| 4 | **Mercado Pago** (PIX + cartão + webhook) | Adequado ao mercado BR |
| 5 | **Deploy documentado** (Railway, Docker, DEPLOY.md) | Time-to-market operacional |

---

## Pontos Críticos (top 5)

| # | Problema | Impacto comercial |
|---|----------|-------------------|
| 1 | **Sem multi-tenant / multi-unidade** | Impossível vender SaaS escalável ou franquias |
| 2 | **`PixConfirmView` aprova pagamento sem gateway** | Fraude, perda financeira, quebra de confiança |
| 3 | **Webhook MP sem validação de assinatura** | Pagamentos falsificados / inconsistência |
| 4 | **LGPD ausente** (CPF + dados de saúde) | Bloqueio de contratos, multas, churn enterprise |
| 5 | **Reset de senha simulado** | Suporte explode; imagem amadora |

---

## Gaps vs. Expectativa de Mercado

| Funcionalidade esperada | Status |
|------------------------|--------|
| Alunos, planos, matrículas | ✅ |
| Treinos + exercícios + vídeo | ✅ |
| Avaliações físicas | ✅ |
| Pagamentos recorrentes reais | 🟠 Parcial (Checkout único; Preapproval incompleto) |
| Check-in / catraca | 🔴 Modelo existe, **sem API/UI operacional** |
| CRM / leads | 🔴 |
| Gestão financeira (DRE, inadimplência) | 🔴 |
| Multi-unidade | 🔴 |
| App mobile | 🔴 |
| Billing SaaS (Stripe/Asaas para academias) | 🔴 |
| MFA / auditoria | 🔴 |

---

## Potencial Comercial

| Métrica | Estimativa |
|---------|------------|
| Ticket SaaS possível | R$ 199–799/mês por unidade |
| CAC (venda consultiva regional) | R$ 600–2.000 |
| LTV (24 meses, churn 6%/mês) | R$ 3.500–7.000 |
| MRR com 50 clientes (pós multi-tenant) | R$ 15k–35k |
| Investível hoje (VC) | **Não** |
| Investível anjo (pre-seed fitness) | **Talvez** — com roadmap SaaS claro |

---

## Risco Consolidado

| Risco | Nível |
|-------|-------|
| Fraude em pagamentos | 🔴 Crítico |
| LGPD | 🔴 Crítico |
| Dependência do founder | 🟠 Alto |
| Regressão sem CI | 🟠 Alto |
| Concorrência Tecnofit/Evo | 🟠 Alto |
| Churn por falta de catraca/financeiro | 🟠 Alto |

---

## Recomendação Final

| Pergunta | Resposta |
|----------|----------|
| Sistema comum? | **Não** — tem profundidade (torneios, MP, 3 portais) |
| SaaS escalável? | **Potencial sim**, após multi-tenant + billing + compliance |
| Enterprise? | **Não** |
| Startup investível? | **Pre-seed apenas**, com correções de segurança |
| Operação B2B forte hoje? | **Para 1 academia**, com ressalvas de pagamento e LGPD |

### Próximos 90 dias (obrigatório antes de vender)

1. Remover ou proteger `PixConfirmView` (apenas ambiente teste)
2. Validar assinatura de webhooks Mercado Pago
3. LGPD mínimo (política, consentimento, exportar/excluir dados)
4. Reset de senha real
5. Modelo `Organizacao` + `tenant_id` (início multi-academia)

---

📄 **Relatório completo:** [BUSINESS_ANALYSIS_REPORT.md](./BUSINESS_ANALYSIS_REPORT.md)
