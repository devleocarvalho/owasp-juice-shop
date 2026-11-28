# 02 — OWASP Juice Shop (Node.js + Angular)

Laboratório DevSecOps completo **sem mocks** aplicado ao projeto oficial **[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)**, a aplicação web intencionalmente vulnerável mais moderna e popular da OWASP.

## Stack e Ferramentas Escolhidas

| Camada | Ferramenta | O que analisa neste projeto | Relatório (artefato) |
| :--- | :--- | :--- | :--- |
| **Código-fonte** | `juice-shop/juice-shop` (checkout oficial no CI) | Backend TypeScript/Express + Frontend Angular | — |
| **SAST** | **Semgrep CE** (`p/javascript`, `p/typescript`, `p/owasp-top-ten`) | Rotas e bibliotecas (`target-app/routes`, `target-app/lib`): SQLi, NoSQLi, XXE, JWT fraco, path traversal | `semgrep_report.json` / `.sarif` |
| **SCA** | **Trivy `fs`** (`vuln,secret`) | Dependências npm oficiais do Juice Shop + detecção de segredos | `trivy_sca_report.json` |
| **IaC** | **Trivy `config`** | `Dockerfile` oficial do Juice Shop + manifestos Kubernetes em `infra/kubernetes/` | `trivy_iac_report.json` |
| **DAST** | **OWASP ZAP** (`zap-baseline.py` / `zap-full-scan.py`) | Imagem oficial `bkimminich/juice-shop:latest` rodando em `http://127.0.0.1:3000` | `zap_report.xml` / `.json` / `.html` |
| **ASPM** | **OWASP DefectDojo API v2** | Produto `OWASP Juice Shop` / Engagement `DevSecOps CI/CD Pipeline` | `defectdojo_consolidated.json` |

## Diagramas (Objetivo 1)
- **1.a Arquitetura do Pipeline:** [`diagramas/1a_pipeline_devsecops.svg`](./diagramas/1a_pipeline_devsecops.svg)
- **1.b Fluxo ante uma Vulnerabilidade:** [`diagramas/1b_flujo_vulnerabilidad.svg`](./diagramas/1b_flujo_vulnerabilidad.svg)

## Como executar
1. Crie um repositório no GitHub com o conteúdo desta pasta.
2. Configure os Secrets `DEFECTDOJO_URL` e `DEFECTDOJO_API_KEY` em **Settings → Secrets and variables → Actions**.
3. Faça `git push` na branch `main` (ou rode manualmente via **Actions → Run workflow** escolhendo `zap_mode: baseline` ou `full`).
4. **Dica de arquitetura:** no *staging*, usamos a imagem pronta `bkimminich/juice-shop:latest` para o pipeline terminar em ~3–4 min (em vez de gastar 15+ min compilando o frontend Angular dentro do runner).

## Estudo e Defesa
Consulte [`PERGUNTAS_E_RESPOSTAS.md`](./PERGUNTAS_E_RESPOSTAS.md) para perguntas específicas sobre o Juice Shop.
