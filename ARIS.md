# Aris — a partir do Kryzz AI (MIT)

Este repositório é um fork de **kriddss3/kryzz-ai**, commit base
`72559de541a4284e494cda2dca73a07cb00d1127` (Kryzz AI 5.13.10, versionCode 110).
Copyright original: Kristofers Kemers (2026), licença MIT — veja `LICENSE`, preservada sem alteração.
O nome visível do app passou a **Aris**; o arquivo `LICENSE` e os créditos ao projeto original
permanecem. A interface continua em inglês, exceto o nome do app.

## O que foi alterado nesta versão (5.13.11-aris.1, versionCode 111)
- Nome visível do app: `Kryzz AI` → `Aris` (`values/strings.xml` + `values-pt-rBR/strings.xml`),
  tela de abertura, título "Sobre", linha "ARIS READY", título de desbloqueio, placeholders
  "Give Aris a task", "Hello! This is Aris speaking.", prompts de identidade do modelo/voz,
  nome da aba padrão de planilhas, pasta da galeria `Pictures/Aris`/`Movies/Aris`,
  título X-OpenRouter-Title `Aris` e pequenas etiquetas visíveis com a marca antiga.
- Créditos mantidos e visíveis: "Based on Kryzz AI by Kristofers Kemers" na tela Sobre e em Ajustes.
- Versão: versionCode 110 → 111; versionName 5.13.10 → 5.13.11-aris.1 (sem downgrade).
- Build somente `arm64-v8a` (`ndk abiFilters` em `app/build.gradle.kts`) para o Galaxy A32.
- Workflow `.github/workflows/build-aris.yml`: compila o Release no GitHub Actions com uma
  chave de assinatura efêmera gerada e descartada dentro do job (nenhuma chave real no código).
  Por isso o certificado muda a cada build: para instalar por cima de uma versão anterior
  com outra assinatura, o Android pode pedir desinstalar antes.

## O que foi mantido como está (de propósito)
- package/applicationId `ai.daylight.assistant`, namespace, ícones, banco de dados e funções reais:
  Crew (bots pessoais com nome, persona, chat próprio e rotinas agendadas), Talk, Run (ferramentas,
  arquivos DOCX/XLSX/PDF/PPTX/SQLite/ZIP gerados), Voice, Make, Find (Wikimedia Commons),
  Inkwell, Memory local, Library e Tune.
- Identificadores internos com o nome antigo (nomes de classes/funções como KryzzGlyph,
  comentários, User-Agent de rede e PRODID de calendário) — não são o nome visível do app.
- Chaves de API: nenhuma embutida. O app continua BYOK como no original: um adulto digita a
  chave (OpenRouter obrigatório para voz e para chat/mídia do OpenRouter; MiniMax opcional para
  chat/agente; Parallel e Fish Audio opcionais) dentro do próprio app instalado, onde ela fica
  criptografada no Android Keystore do aparelho. Os modelos não rodam no celular: as mensagens
  vão ao provedor escolhido e o uso pode gerar custo no provedor — os avisos de custo do
  original (ex.: teto por execução no Run) foram mantidos.
- Sem conta/login próprios do Aris: o Kryzz AI original não tem login; nada foi inventado.

## Limites honestos
- Interface em inglês: o projeto original só tem `app_name` em recursos; todo o restante do
  texto visível está fixo no código Kotlin (Home, Talk, Run, Voice, Make, Find, Crew, Tune,
  onboarding etc.). Traduzir tudo com segurança exigiria uma refatoração de recursos string por
  string, que não foi feita aqui — por isso NÃO afirmamos "todo em português". Só o nome do app
  tem recurso pt-BR.
- Não testado no Galaxy A32 até Play instalar e abrir o APK com um adulto por perto e relatar
  telas/erros. Validação feita fora do aparelho: aapt/apksigner/SHA-256 do APK compilado.
- Sem chave real de provedor neste build: chat ao vivo, voz, mídia, rotinas e o teste de chave
  só funcionam com a chave de um adulto digitada no aparelho. Nada disso foi prometido como grátis/ilimitado.
- Seleção de modelo por bot individual: não confirmada no código lido; o modelo é o escolhido
  nas configurações gerais/provedor do app, como no original.

## Build
JDK 17, Android SDK platform 35, Build Tools 35.0.0, Gradle wrapper do projeto.
`./gradlew assembleRelease` com as variáveis `KRYZZ_KEYSTORE`, `KRYZZ_STORE_PASSWORD`,
`KRYZZ_KEY_ALIAS`, `KRYZZ_KEY_PASSWORD` apontando para a chave de assinatura (no CI, efêmera).
