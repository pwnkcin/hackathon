# Hackathon

### Objetivo

Construir uma solução prática e demonstrável que atenda aos requisitos do bootcamp, enfatizando criatividade na aplicação e na topologia de infraestrutura. A entrega deve incluir código da aplicação (Go), containers Docker, módulos Terraform para GCP, integração com WAF (Cloudflare) e pipeline CI/CD com validações de segurança.

### Critérios

- Criatividade na solução e na topologia de infra.
- Qualidade técnica: código em Go, containers não-root, testes unitários, segurança (security headers) e observabilidade mínima.
- Infraestrutura provisionada via Terraform (módulos) na Google Cloud (usar créditos disponíveis).
- Integração com WAF (Cloudflare) e domínio (opcional).
- Pipeline CI/CD com GitFlow, validação de testes e verificação SAST (Trivy ou Checkov).

---

### Requisitos técnicos

- Aplicação
    - Desenvolver uma API CRUD em Go
        - Endpoints: Create (POST), Read (GET), Update (PUT), Delete (DELETE)
        - Projeto em Go com organização por packages (cmd/, internal/, pkg/)
    - Banco de dados: Cloud SQL (Postgres) ou Firestore/Datastore (se preferir NoSQL). A API usará conexão segura (TLS) e pooling.
    - Docker:
        - Dockerfile multi-stage para reduzir imagem final.
        - Imagem não-root: criar usuário não-root e usar ENTRYPOINT com esse usuário.
    - Testes unitários: testes em Go (go test) cobrindo handlers, services e acesso a dados (com mocks).
    - Security Headers: configurar headers essenciais (Content-Security-Policy, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Strict-Transport-Security) no middleware da API.

- Infraestrutura
    - Provedor: Google Cloud Platform (usar créditos de R$1600,00)
    - IaC: Terraform organizado em módulos (network, compute, db, storage, k8s)
    - WAF: Cloudflare configurado para proteger o domínio / endpoint público e aplicar regras WAF
    - Domínio: opção de comprar ou conectar domínio existente; usar Cloudflare como DNS

- CI/CD
    - Provedor sugerido: GitHub Actions (exemplo), mas pode ser GitLab CI ou Azure DevOps conforme preferência.
    - Branching model: GitFlow (branches feature, develop, release, master/main)
    - Steps obrigatórios:
        - Execução de testes unitários
        - SAST: Trivy para imagens/artefatos e Checkov para análise de Terraform

### Entregáveis

- Código da API em Go com Dockerfile e testes
- Módulos Terraform para GCP
- Workflow CI/CD
- README com instruções para rodar localmente (docker-compose/pg) e validar entrega
- Checklist de avaliação com passos para o avaliador
- Repostitório com todos os códigos (De preferência segregado, conforme gosto)