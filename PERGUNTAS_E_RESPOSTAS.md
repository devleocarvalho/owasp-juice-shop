# Perguntas e Respostas — 02 OWASP Juice Shop (Node.js + Angular)

Guia específico de estudo e defesa oral para o projeto **`02-owasp-juice-shop`**.

---

### 1. Por que escolher o OWASP Juice Shop para um pipeline DevSecOps?
O **OWASP Juice Shop** é uma aplicação moderna em **Node.js / TypeScript (Express)** e **Angular** que cobre todo o **OWASP Top 10** (SQLi, NoSQLi, XSS, XXE, Broken Access Control, segredos expostos, SSRF) e possui ecossistema npm real com dezenas de dependências. Ele valida perfeitamente SAST, SCA, IaC e DAST sem precisar criar código artificial.

### 2. Por que o Semgrep escaneia `target-app/routes` e `target-app/lib` com `p/typescript` e `p/javascript`?
Porque o backend do Juice Shop é escrito em **TypeScript** (`routes/` e `lib/`), onde vivem as consultas ao banco, autenticação JWT, uploads e APIs REST. Focar nesses diretórios com `p/javascript`, `p/typescript` e `p/owasp-top-ten` encontra vulnerabilidades reais críticas/altas sem desperdiçar tempo de CI analisando bibliotecas compiladas do frontend.

### 3. Por que o staging usa a imagem oficial `bkimminich/juice-shop:latest` em vez de `docker build` do zero?
Compilar o frontend Angular e o backend TypeScript do Juice Shop do zero leva mais de 10–15 minutos em runners gratuitos do GitHub Actions e consome muita memória. Usando o código-fonte clonado (`juice-shop/juice-shop`) para SAST/SCA/IaC e a imagem oficial `bkimminich/juice-shop:latest` para o DAST com OWASP ZAP, o pipeline mantém cobertura 100% real e termina em poucos minutos.

### 4. Qual é a limitação do OWASP ZAP em uma SPA (Single Page Application) como o Angular do Juice Shop?
Um *spider* HTML tradicional não enxerga rotas renderizadas dinamicamente via JavaScript no Angular. Por isso, o `zap-baseline.py` captura cabeçalhos HTTP, cookies, CORS e endpoints expostos de forma rápida, enquanto o **Ajax Spider** / `zap-full-scan.py` (disponível via `workflow_dispatch`) explora a SPA dinamicamente — e justamente por essa limitação do DAST em SPAs é que o **SAST (Semgrep)** é indispensável no backend.

### 5. Por que o Trivy SCA encontra tantas vulnerabilidades no Juice Shop?
O Juice Shop mantém propositalmente bibliotecas npm antigas e uma grande árvore de **dependências transitivas** (pacotes puxados por outros pacotes). Como o Trivy `fs` analisa o lockfile inteiro cruzando com NVD e GitHub Advisories, reporta CVEs reais mesmo em bibliotecas que o time não importou diretamente.

### 6. Como justificar o Falso Positivo de exemplo triado no DefectDojo para o Juice Shop?
Na triagem, um alerta como *Cross-Domain Misconfiguration* (CORS permissivo) em endpoints públicos somente-leitura (como o catálogo de produtos ou `/rest/admin/application-version`) sem cookies de sessão autenticados pode ser marcado como `False Positive` (ou `Risk Accepted`) com justificativa registrada via API v2, reduzindo o ruído operacional para que o time foque primeiro em SQLi, XXE e CVEs críticos.

### 7. Como demonstrar o comportamento de bloqueio e aprovação dos Quality Gates no Juice Shop?
- **Gate A (Aviso):** roda após SAST/SCA/IaC com `continue-on-error: true`, permitindo subir `bkimminich/juice-shop` e executar o OWASP ZAP.
- **Gate B (Bloqueante):** após o DefectDojo, aplica `Críticas ≤ 0`, `Altas ≤ 0`, `Médias ≤ 10`, falhando com `exit 1` e pulando `7. Deploy Producción`.
- Para demonstrar uma execução **aprovada** (`exit 0`) no contexto de um projeto legado com centenas de achados, pode-se aplicar a estratégia real de mercado de **baseline / limiar progressivo** (ex.: bloquear apenas *novas* vulnerabilidades críticas/altas ou demonstrar a correção de um conjunto controlado de achados em branch de teste).
