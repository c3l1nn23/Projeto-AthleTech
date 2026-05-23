# Relatório Executivo de Análise de Negócio e Maturidade SaaS

## AthleTech — Sistema de Gestão de Academia

| Metadado | Valor |
|----------|-------|
| **Repositório** | `Projeto-AthleTech` |
| **Produto** | Plataforma de gestão fitness (academia) |
| **Data** | 23 de maio de 2026 |
| **Escopo** | Auditoria read-only (código + docs + deploy) |
| **Perspectiva** | Investidor · CTO externo · Consultoria B2B SaaS |

---

## Sumário Executivo

O **AthleTech** é um **monólito Django** com frontend **HTML/CSS/JS vanilla**, API **REST + JWT**, PostgreSQL e integração **Mercado Pago**. Evoluiu de **protótipo acadêmico (P1 Univassouras)** para deploy em produção (**Railway**), com funcionalidades que vão além de um CRUD básico: **prescrição de treinos**, **avaliações físicas**, **pagamentos digitais** e um **módulo de torneios com chaveamento** — raro em MVPs fitness.

### Veredito estratégico

| Pergunta | Resposta honesta |
|----------|------------------|
| É só um sistema comum de academia? | **Não** — tem profundidade de domínio e integração de pagamentos |
| Tem potencial de SaaS escalável? | **Sim, condicional** — exige multi-tenant, billing SaaS e compliance |
| É enterprise-ready? | **Não** |
| É startup investível hoje? | **Não para VC**; **talvez pre-seed** com roadmap e correções críticas |
| Operação B2B forte hoje? | **Para 1 unidade**, com riscos de pagamento e LGPD |

### Score geral

| Métrica | Valor |
|---------|:-----:|
| **Maturidade SaaS** | **48/100** |
| **Classificação** | MVP avançado → SaaS inicial (single-tenant) |
| **PMF academia pequena** | Moderado (6/10) |
| **PMF rede/franquia** | Baixo (2/10) |

---

# ETAPA 1 — Mapeamento do Repositório

## 1.1 Estrutura detectada

```
Projeto-AthleTech/
├── README.md                      # Origem acadêmica (P1)
├── Procfile, railway.toml, nixpacks.toml
├── SOLUCAO_RAILWAY.md
└── academia_backend/              # 100% do produto
    ├── academia_project/          # settings, urls, wsgi
    ├── academia/                  # único app de domínio
    │   ├── models.py              # 15 entidades
    │   ├── views.py               # ~1.922 linhas
    │   ├── serializers.py
    │   ├── permissions.py
    │   ├── middleware.py
    │   ├── services/mercadopago.py
    │   ├── migrations/            # 0001–0011
    │   └── tests.py               # 14 testes
    ├── static/
    │   ├── html/                  # 11 páginas
    │   ├── js/                    # 12 scripts
    │   └── css/                   # 14 folhas
    ├── scripts/                   # seed, setup, vídeos
    ├── Dockerfile, start.sh, DEPLOY.md
    └── requirements.txt           # 12 dependências
```

**Total aproximado:** ~89 arquivos versionados — projeto compacto, alta concentração em poucos arquivos.

## 1.2 Stack tecnológica

| Área | Tecnologia | Evidência |
|------|------------|-----------|
| **Backend** | Django 5.x + DRF | `requirements.txt`, `settings.py` |
| **Frontend** | HTML5 + CSS3 + JS (não React) | `static/html`, `static/js` |
| **Banco** | PostgreSQL | `DATABASE_URL` / `dj-database-url` |
| **Auth** | JWT (SimpleJWT) + sessão Django | `SIMPLE_JWT`, `login_view` |
| **Deploy** | Docker + Railway + Gunicorn | `Dockerfile`, `railway.toml` |
| **Estáticos** | WhiteNoise | `CompressedManifestStaticFilesStorage` |
| **Realtime** | — | **Ausente** |
| **Storage** | Filesystem local (`MEDIA_ROOT`) | **Não S3** |
| **Billing B2C** | Mercado Pago (PIX + Checkout Pro) | `services/mercadopago.py` |
| **Billing SaaS** | — | **Ausente** (Stripe/Asaas não integrados) |
| **Filas** | — | Celery mencionado só em `.gitignore` |
| **Cache** | — | Não configurado |
| **CI/CD** | — | Sem `.github/workflows` |

## 1.3 Padrões arquiteturais

| Padrão | Avaliação |
|--------|-----------|
| Monólito modular Django | ✅ Adequado para estágio atual |
| App único de domínio | ⚠️ Tudo em `academia` — escala mal em equipe |
| Service layer | ⚠️ Só Mercado Pago isolado |
| ViewSets DRF | ✅ Router + CRUD consistente |
| God file | 🔴 `views.py` concentra API + páginas + pagamentos |
| Multi-tenant | 🔴 Inexistente |

## 1.4 Módulos funcionais detectados (automático)

| Módulo | Implementação | Maturidade |
|--------|---------------|:----------:|
| Alunos (`Usuario`) | Model + API + portais | Alta |
| Planos | CRUD + vitrine | Alta |
| Matrículas | Model + automação pós-pagamento | Média-alta |
| Treinos / exercícios | CRUD + vídeo URL + M2M séries | Alta |
| Avaliações físicas | IMC automático, perímetros | Alta |
| Personal / professor | Role + dashboard + CREF | Média |
| Pagamentos | PIX, cartão, webhook MP | Média |
| Torneios | Chaves, fases, resultados JSON | **Alta (diferencial)** |
| Frequência (check-in) | **Modelo apenas** | Baixa |
| Dashboard | API agregada | Média |
| CRM | — | Ausente |
| Controle de acesso / catraca | — | Ausente |
| Multi-unidade | — | Ausente |
| App mobile | — | Ausente (web responsiva) |
| Notificações | Toast UI apenas | Baixa |
| Billing SaaS | — | Ausente |

---

# ETAPA 2 — Análise de Negócio

## 2.1 Público-alvo endereçável

| Segmento | Aderência | Comentário |
|----------|:---------:|------------|
| Academias independentes (1 unidade, 50–400 alunos) | **Alta** | Core do produto |
| Studios / boxes pequenos | **Média** | Falta check-in; torneios ajudam crossfit |
| Personal trainers solo | **Baixa** | Sem agenda/comissão |
| Redes regionais (2–10 unidades) | **Baixa** | Sem multi-tenant |
| Franquias nacionais | **Nula** | Sem isolamento + SLA |
| Condomínios / corporativo | **Baixa** | — |

## 2.2 Problemas que o sistema resolve

| Dor operacional | Como resolve | Impacto |
|-----------------|--------------|---------|
| Matrícula manual / planilha | Planos + matrícula + pagamento online | Reduz 2–5h/semana na recepção |
| Treino no papel / WhatsApp | Biblioteca + prescrição digital | Escala professor |
| Cobrança informal | Mercado Pago PIX/cartão | Melhora conversão e rastreio |
| Engajamento baixo | Torneios internos gamificados | **Diferencial de retenção** |
| Avaliações físicas dispersas | Histórico centralizado | Valor percebido pelo aluno |

## 2.3 O que NÃO resolve (gaps comerciais)

- Inadimplência automatizada (régua de cobrança)
- Conciliação financeira / DRE
- Catraca e bloqueio de acesso por mensalidade
- CRM de leads (trial, visitante, follow-up)
- Comissão de personal
- Multi-unidade consolidada
- App nativo com push

**Impacto:** em vendas contra **Tecnofit, Evo, Next Fit, Pacto**, o AthleTech perde em **operação completa**; ganha em **simplicidade + torneios + custo**.

## 2.4 Product-Market Fit

| Dimensão | Score | Evidência |
|----------|:-----:|-----------|
| Problema real (academia pequena) | 7/10 | Fluxos core completos |
| Solução completa vs. concorrentes | 4/10 | Faltam catraca, financeiro, app |
| Willingness to pay (SaaS) | 5/10 | Sem billing SaaS implementado |
| Retenção estrutural (lock-in) | 4/10 | Dados exportáveis; sem hardware |
| Expansão dentro da conta | 3/10 | Sem upsell por módulo |

**PMF atual:** adequado para **early adopters** (academia tech-friendly); **insuficiente** para redes.

## 2.5 Potencial comercial

### Modelo de receita possível

| Camada | Modelo | Existe hoje? |
|--------|--------|:------------:|
| **B2C** | Aluno paga mensalidade à academia | ✅ Mercado Pago |
| **B2B SaaS** | Academia paga licença mensal à plataforma | 🔴 |
| **Setup / implantação** | Taxa única onboarding | 🔴 |
| **Take rate** | % sobre transações | 🔴 |

### Métricas estimadas (hipóteses — mercado BR)

| Métrica | Faixa |
|---------|-------|
| Ticket médio SaaS | R$ 199 – R$ 799 / mês / unidade |
| CAC outbound | R$ 600 – R$ 2.000 |
| Churn mensal (sem suporte) | 6% – 12% |
| LTV 24 meses | R$ 3.500 – R$ 7.000 |
| MRR (50 academias, ano 3) | R$ 15k – R$ 35k |

### Lock-in operacional

| Fator | Força |
|-------|:-----:|
| Histórico de treinos/avaliações | Média |
| Integração pagamento | Média |
| Catraca / hardware | Nenhuma |
| Contrato multi-ano | Nenhuma |

## 2.6 Classificação de maturidade SaaS

```
[ Hobby ]────[ MVP ]────[ SaaS Inicial ]────[ SaaS B2B ]────[ Enterprise ]
                  ▲              ▲
            origem P1      estado atual
```

| Estágio | Critério | AthleTech |
|---------|----------|-----------|
| Hobby | Código experimental | Superado |
| MVP | Core funciona, 1 cliente | **Sim** |
| SaaS inicial | Multi-cliente, billing | **Parcial** (multi-cliente não) |
| SaaS B2B sério | Tenant, SLA, compliance | Não |
| Enterprise | SSO, auditoria, MFA | Não |

---

# ETAPA 3 — Análise Técnica

## 3.1 Arquitetura

### Pontuação detalhada

| Critério | Nota | Observação |
|----------|:----:|------------|
| Modularidade | 45 | Um app; views monolíticas |
| Organização | 50 | Models/serializers OK; views não |
| Desacoplamento | 40 | Pagamentos duplicados em views |
| Escalabilidade | 36 | Sem cache, filas, S3 |
| Manutenção | 45 | Onboarding dev difícil em `views.py` |
| Clean code | 42 | Lógica repetida (`_criar_matricula`) |

### APIs REST

| Aspecto | Status |
|---------|--------|
| REST | ✅ |
| GraphQL | ❌ |
| OpenAPI/Swagger | ❌ |
| Versionamento (`/v1/`) | ❌ |
| Throttling | ❌ |
| Documentação | README manual |

**Endpoints principais** (`academia/urls.py`):

| Grupo | Rotas |
|-------|-------|
| Auth | `/api/auth/login/`, `register/`, `token/*`, `password-reset/` |
| Core | `/api/planos/`, `usuarios/`, `matriculas/`, `treinos/` |
| Pagamentos | `/api/payments/pix/*`, `cartao/`, `mercadopago/webhook/` |
| Torneios | `/api/torneios/` + participantes, fases, chaves, resultados |
| Util | `/api/dashboard/`, `config/public/` |

### RBAC

| Role | Permissões |
|------|------------|
| `aluno` | Portal, treinos próprios, pagamentos |
| `professor` | Gerenciar treinos, listar alunos |
| `admin` | CRUD usuários, planos, torneios |
| `superuser` | Django admin completo |

**Implementação:** `Usuario.role` + `IsAcademiaAdmin`, `IsProfessorOrAdmin` — sem Django Groups, sem permissões granulares por recurso.

## 3.2 Segurança

### Controles presentes

- `SECRET_KEY` via env (`python-decouple`)
- HSTS, cookies secure, SSL redirect em produção
- PostgreSQL com SSL configurável
- JWT + validadores de senha Django
- CSRF desabilitado apenas em `/api/` (padrão comum com JWT)
- `UsuarioViewSet` com checagens manuais em `destroy`

### Lacunas críticas (impacto comercial direto)

| # | Lacuna | Severidade | Impacto |
|---|--------|:----------:|---------|
| 1 | **`PixConfirmView` marca pedido aprovado sem validar MP** | 🔴 | Qualquer aluno autenticado pode ativar matrícula sem pagar |
| 2 | **Webhook MP sem validação de assinatura** | 🔴 | Terceiros podem simular aprovação |
| 3 | **Chave PIX hardcoded em `config.js`** | 🔴 | Exposição + inconsistência com env |
| 4 | Reset de senha retorna sucesso sem enviar email | 🔴 | Suporte + percepção amadora |
| 5 | `BLACKLIST_AFTER_ROTATION` sem `token_blacklist` app | 🟠 | Tokens revogados podem falhar silenciosamente |
| 6 | CPF + dados de saúde sem LGPD | 🔴 | Bloqueio legal em contratos |
| 7 | MFA ausente | 🟠 | Requisito enterprise |
| 8 | Audit trail ausente | 🟠 | Due diligence reprova |

**Trecho crítico — confirmação PIX simulada:**

```1253:1273:academia_backend/academia/views.py
class PixConfirmView(APIView):
    permission_classes = [permissions.IsAuthenticated]

    def post(self, request, pedido_id):
        ...
        # marcar como aprovado (simulação de webhook)
        pedido.status = Pedido.STATUS_APROVADO
        pedido.save()
        self._criar_matricula_se_necessario(pedido)
```

**Impacto comercial:** vender o sistema com esse endpoint em produção é **inaceitável** — risco de fraude, chargeback e perda total de credibilidade B2B.

### OWASP (resumo)

| Categoria | Risco |
|-----------|:-----:|
| A01 Broken Access Control | **Alto** (PixConfirm, webhook) |
| A02 Cryptographic Failures | Médio (dados sensíveis em claro) |
| A04 Insecure Design | Alto (confundir B2C payment com billing SaaS) |
| A05 Security Misconfiguration | Médio (ALLOWED_HOSTS dinâmico Railway) |
| A07 Identification Failures | Alto (reset senha, sem MFA) |

## 3.3 Banco de dados

### Modelos e relacionamentos

| Modelo | Relacionamentos chave |
|--------|----------------------|
| `Usuario` | Central — FK em quase tudo |
| `Plano` → `Matricula` | 1:N |
| `Treino` ↔ `Exercicio` | M2M via `TreinoExercicio` |
| `Pedido` | `Usuario`, `Plano` — pagamentos |
| `Torneio` → `Fase` → `Chave` → `Resultado` | Hierarquia rica |

### Performance

| Aspecto | Status |
|---------|--------|
| Índices em IDs MP | ✅ `db_index` em payment/subscription |
| Índices compostos tenant | N/A |
| N+1 em listagens | Risco em ViewSets sem `select_related` |
| Particionamento | Não |

### Multi-tenant

**Ausente.** Todos os dados compartilham o mesmo schema. Escalar para N academias no mesmo deploy exigiria `Organizacao` + row-level security ou `django-tenants`.

## 3.4 DevOps

| Item | Status | Nota |
|------|--------|:----:|
| Dockerfile | ✅ Python 3.11-slim | |
| docker-compose | ❌ | Fricção dev local |
| CI/CD | ❌ | Regressões prováveis |
| Deploy Railway | ✅ Documentado | |
| Backups | ⚠️ Depende do PaaS/Neon | Não codificado |
| Monitoramento (Sentry/Datadog) | ❌ | |
| Logs estruturados | ⚠️ Parcial (MP service) | |
| Observabilidade | ❌ | |

**Custo infra estimado (1 academia):** R$ 50–150/mês (Railway + PostgreSQL managed).

---

# ETAPA 4 — UX/UI

## 4.1 Superfície de interface

| Página | Persona | Função |
|--------|---------|--------|
| `home.html` | Público | Marketing |
| `login.html` / `cadastro_frontend.html` | Todos | Auth |
| `portal_frontend.html` | Aluno | Hub |
| `admin_dashboard.html` | Admin | Gestão (~1.200 linhas JS) |
| `professor_dashboard.html` | Professor | Treinos/alunos |
| `treinos_frontend.html` | Aluno | Execução |
| `planos_frontend.html` / `checkout_frontend.html` | Aluno | Venda |
| `torneio.html` | Aluno/Admin | Competições |
| Django Admin | Admin técnico | CRUD completo |

## 4.2 Avaliação UX

| Critério | Nota | Comentário |
|----------|:----:|------------|
| Aparência enterprise | 42 | Moderno para MVP; não corporate |
| Experiência do operador | 58 | Dashboards funcionais |
| Responsividade | 65 | CSS dedicado + menu mobile |
| Dashboards | 52 | Métricas básicas; sem BI |
| Onboarding | 40 | Depende de scripts manuais |
| Fluxo operacional | 60 | Matrícula→pagamento OK |
| Mobile readiness | 55 | Web responsiva, não PWA formal |

## 4.3 Pontos UX que vendem vs. prejudicam

| ✅ Vende | ❌ Prejudica |
|---------|------------|
| Fluxo checkout com regras por tipo de plano (`config.js`) | PIX key no frontend |
| Toasts e feedback visual | Sem onboarding guiado |
| Portais separados por role | Admin JS muito grande (manutenção) |
| Torneio com UX dedicada | Sem app nativo |

---

# ETAPA 5 — Monetização

## 5.1 O que existe (B2C — academia cobra aluno)

| Mecanismo | Status | Detalhe |
|-----------|--------|---------|
| Planos com preço/duração | ✅ | `Plano.preco`, `duracao_dias` |
| Pedido UUID | ✅ | `Pedido.id_publico` |
| PIX via MP | ✅ | QR ou redirect Checkout Pro |
| Cartão via Checkout Pro | ✅ | Pagamento **único** |
| Webhook MP | ✅ | Sem assinatura HMAC |
| Assinatura recorrente MP | 🟠 | Campos existem; fluxo principal usa `is_subscription=False` |
| Renovação automática matrícula | 🟠 | Parcial via webhook |

## 5.2 O que NÃO existe (B2B SaaS — plataforma cobra academia)

| Gap | Impacto comercial |
|-----|-------------------|
| **Billing SaaS (Stripe/Asaas)** | **Crítico** — sem MRR da plataforma |
| Planos/tiers da plataforma | Crítico |
| Quotas (alunos, professores) | Alto |
| Trial 14 dias | Alto |
| Upgrade/downgrade self-service | Alto |
| Faturamento NF / boleto B2B | Médio |

> **Nota:** O plugin Stripe no Cursor é relevante para o **próximo estágio** — cobrar academias — não para o fluxo atual Mercado Pago (B2C).

## 5.3 Modelo de pricing sugerido (quando SaaS estiver pronto)

| Plano | Preço/mês | Limite | Módulos |
|-------|-----------|--------|---------|
| Starter | R$ 199 | 100 alunos | Core + pagamentos |
| Growth | R$ 399 | 300 alunos | + torneios + relatórios |
| Pro | R$ 699 | 800 alunos | + API + multi-unidade |
| Enterprise | Custom | Ilimitado | SSO, SLA, DPA |

---

# ETAPA 6 — Diferenciais Competitivos

## 6.1 Comparativo implícito

| Capacidade | AthleTech | Tecnofit/Evo/Pacto |
|------------|:---------:|:------------------:|
| Matrículas + planos | ✅ | ✅ |
| Catraca | ❌ | ✅ |
| Financeiro / inadimplência | ❌ | ✅ |
| App mobile | ❌ | ✅ |
| Treinos digitais | ✅ | ✅ |
| Torneios com chaveamento | ✅ | Raro |
| Preço / simplicidade | ✅ Vantagem | ❌ Caro/complexo |
| Multi-unidade | ❌ | ✅ |
| Tempo de implantação | ✅ Rápido | ❌ Longo |

## 6.2 Diferenciais defensáveis

| Diferencial | Defensibilidade | Comentário |
|-------------|:---------------:|------------|
| Módulo torneios completo | **Média-alta** | Copiável, mas raro em MVPs |
| Prescrição + vídeo + avaliações | Baixa | Commodity |
| Stack Django enxuta | Baixa | Fácil replicar |
| Integração MP Brasil | Baixa | Padrão de mercado |
| UX simples para academia pequena | Média | Posicionamento |

## 6.3 Barreiras de entrada

| Barreira | Altura |
|----------|:------:|
| Tecnológica | Baixa |
| Regulatória (LGPD) | Média (se corrigir primeiro, vira vantagem) |
| Distribuição (canal academias) | Alta |
| Hardware (catraca) | Alta — AthleTech não tem |

---

# ETAPA 7 — Pontos Fortes e Fracos

## 7.1 Fortes

| Ponto | Impacto comercial |
|-------|-------------------|
| Domínio fitness modelado com profundidade | Reduz customização por cliente |
| Torneios (chaves, fases, JSON resultados) | Retenção, marketing, diferenciação |
| Fluxo pagamento → matrícula automático | Eficiência operacional |
| 3 portais (aluno/professor/admin) | Venda B2B para operação real |
| Mercado Pago + webhook | Pagamento local nativo |
| Deploy production-minded | Demo e piloto rápidos |
| API REST documentada no README | Integrações futuras |
| Avaliações com IMC automático | Valor percebido pelo aluno |

## 7.2 Fracos

| Problema | Impacto comercial |
|----------|-------------------|
| Sem multi-tenant | Impossível SaaS escalável |
| Fraude em `PixConfirmView` | **Inviabiliza produção séria** |
| Webhook sem assinatura | Perda financeira / dados |
| LGPD ausente | Contratos bloqueados |
| Sem catraca/check-in operacional | Perde vs. Tecnofit |
| Sem CRM/financeiro | Não substitui ERP |
| `views.py` 1.922 linhas | Velocidade de feature cai |
| 14 testes apenas | Regressão em vendas |
| README raiz ainda "protótipo P1" | Due diligence negativa |
| Assinatura recorrente incompleta | Expectativa errada na venda |

---

# ETAPA 8 — SWOT

| **Forças** | **Fraquezas** |
|------------|---------------|
| Módulo torneios diferenciado | Sem multi-tenant |
| Integração Mercado Pago | Falhas críticas de pagamento |
| 3 personas operacionais | Sem catraca/CRM/financeiro |
| Stack Python acessível | LGPD e segurança imaturas |
| Deploy documentado | God file `views.py` |
| Custo infra baixo | Origem acadêmica visível |

| **Oportunidades** | **Ameaças** |
|-------------------|-------------|
| SaaS para academias do interior | Tecnofit, Evo, Next Fit |
| Gamificação como marca | Apps gratuitos (planilha + MP) |
| Parceria com consultorias fitness | Multas LGPD |
| Stripe/Asaas para billing SaaS | Founder bottleneck |
| PWA antes de app nativo | Churn por falta de suporte |

---

# ETAPA 9 — Roadmap Estratégico

## 🚀 Curto prazo (0–3 meses) — *Bloqueadores comerciais*

| # | Iniciativa | Impacto |
|---|------------|---------|
| 1 | **Remover/proteger `PixConfirmView`** em produção | Elimina fraude |
| 2 | Validar assinatura webhooks Mercado Pago | Segurança pagamentos |
| 3 | Remover PIX key de `config.js` | Compliance |
| 4 | Reset de senha real (email) | Operação |
| 5 | LGPD: política, consentimento, export/delete | Vendas |
| 6 | CI (GitHub Actions: test + migrate) | Qualidade |
| 7 | Corrigir JWT blacklist | Segurança sessão |
| 8 | Refatorar `views.py` em pacote | Velocidade dev |

## 🏢 Médio prazo (3–9 meses) — *Caminho SaaS*

| # | Iniciativa | Impacto |
|---|------------|---------|
| 1 | Modelo `Organizacao` + `tenant_id` | Multi-academia |
| 2 | Billing SaaS (Stripe ou Asaas) | MRR |
| 3 | API de check-in / frequência | Paridade mercado |
| 4 | MFA para admins | Enterprise path |
| 5 | Audit log | Due diligence |
| 6 | S3 para media | Escala horizontal |
| 7 | OpenAPI + `/api/v1/` | Integrações |
| 8 | Relatório financeiro básico | Retenção |

## 🌎 Longo prazo (9–24 meses) — *Escala*

| # | Iniciativa | Impacto |
|---|------------|---------|
| 1 | App mobile (React Native / Flutter) | Competir com Evo |
| 2 | Integração catraca (API fabricantes) | Lock-in |
| 3 | CRM + automação WhatsApp Business | Aquisição alunos |
| 4 | Multi-unidade / franquia | Ticket médio ↑ |
| 5 | BI e inadimplência preditiva | ARPU ↑ |
| 6 | Marketplace de aulas/conteúdo | Nova receita |

---

# ETAPA 10 — Score Final

## 10.1 Tabela de notas

| Categoria | Nota (0–100) | Peso sugerido |
|-----------|:------------:|:--------------:|
| Arquitetura | **54** | 15% |
| Segurança | **38** | 20% |
| LGPD | **20** | 10% |
| UX/UI | **60** | 10% |
| Escalabilidade | **36** | 10% |
| Monetização | **42** | 15% |
| Produto (fitness) | **62** | 10% |
| Potencial B2B SaaS | **38** | 5% |
| DevOps | **50** | 5% |
| Enterprise Readiness | **30** | 10% |

## 10.2 Score ponderado

**Maturidade geral: 48/100**

## 10.3 Classificação e chance comercial

| Classificação | Descrição |
|---------------|-----------|
| **Atual** | MVP avançado / SaaS inicial single-tenant |
| **Meta 12 meses** | SaaS B2B inicial (com multi-tenant + billing) |
| **Meta 24 meses** | SaaS B2B sério (50+ academias) |

| Canal | Probabilidade 12m |
|-------|:-----------------:|
| Venda direta academia pequena | 35–50% |
| Rede 3+ unidades | <10% |
| Investimento anjo pre-seed | 25–40% |
| Investimento VC Seed | <10% |

---

# Análise de Código e Equipe

| Indicador | Avaliação |
|-----------|-----------|
| Organização models/serializers | Boa |
| Padronização DRF | Média |
| Senioridade aparente | Júnior-pleno com decisões pontuais sênior (MP, torneios) |
| Contratação dev Django | Fácil |
| Onboarding no código | Difícil (`views.py`, JS dashboards grandes) |
| Documentação | README backend bom; raiz desatualizado |
| Dívida técnica | **Alta** em views e segurança de pagamentos |

---

# Potencial: Sistema comum vs. Startup investível

| Dimensão | Avaliação |
|----------|-----------|
| Sistema comum de planilha+WhatsApp | **Superior** |
| ERP fitness maduro | **Inferior** |
| SaaS escalável | **Potencial**, não realidade |
| Produto enterprise | **Não** |
| Operação B2B 1 unidade | **Viável** com correções |
| Startup investível | **Pre-seed condicional** |

### O que impressiona investidor técnico

- Modelagem de torneios (complexidade de domínio)
- Webhook e serviço Mercado Pago estruturado
- Migrations evolutivas e deploy Railway
- Separação de permissões por persona

### O que mata due diligence

- `PixConfirmView` em produção
- README "protótipo P1"
- LGPD ignorada com dados de saúde
- Sem MRR / sem tenant model
- 14 testes

---

# Recomendação Final

## Para o fundador

1. **Posicione honestamente:** MVP forte para **1 academia**, não plataforma nacional ainda.
2. **Não venda para redes** até multi-tenant existir.
3. **Corrija pagamentos antes de qualquer marketing** — 1 caso de fraude destrói o negócio.
4. **Use torneios como gancho comercial** — é o diferencial mais defensável hoje.
5. **Próximo salto de receita:** billing SaaS (Stripe/Asaas) separado do MP dos alunos.

## Para investidor

| Investir? | Condição |
|-----------|----------|
| VC Seed | Não agora |
| Anjo pre-seed | Sim, ticket pequeno, se roadmap 6m incluir tenant + billing + security fix |
| Estratégico (rede academias) | Parceria piloto, não aquisição |

---

# Anexos

## A — Inventário de dependências

```
Django, djangorestframework, djangorestframework-simplejwt,
django-cors-headers, python-decouple, Pillow, PyJWT,
whitenoise, dj-database-url, gunicorn, psycopg2-binary, mercadopago
```

## B — Entidades de domínio

`Usuario`, `Plano`, `Matricula`, `Exercicio`, `Treino`, `TreinoExercicio`, `Avaliacao`, `Frequencia`, `Pedido`, `Torneio`, `ParticipanteTorneio`, `FaseTorneio`, `ExercicioFase`, `Chave`, `ResultadoPartida`

## C — Matriz feature × mercado

| Feature | AthleTech | Mercado exige |
|---------|:---------:|:-------------:|
| Treinos | ✅ | ✅ |
| Pagamentos | ✅ | ✅ |
| Torneios | ✅ | Opcional |
| Catraca | ❌ | ✅ |
| Financeiro | ❌ | ✅ |
| Multi-unidade | ❌ | ✅ (redes) |
| SaaS billing | ❌ | ✅ (plataforma) |

---

*Relatório gerado por auditoria estática. Não substitui pentest, entrevistas com operadores de academia ou análise financeira da empresa.*

**Documento complementar:** [BUSINESS_SCORECARD.md](./BUSINESS_SCORECARD.md)
