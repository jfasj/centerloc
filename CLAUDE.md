# CENTERLOC — Sistema de Gestão de Locação

Sistema web de gestão da CENTERLOC (locadora de veículos e equipamentos pesados, Complexo de Suape/PE):
frota, locatários, clientes e fornecedores, propostas, contratos, notas de débito/faturas, declarações de
faturamento, contas a pagar e a receber, fluxo de caixa com conciliação bancária (OFX/PDF), importação de
XML de NF-e, plano de contas, DRE por ativo e relatórios.

## Arquitetura
- **Arquivo único: `index.html`** (~8.700 linhas, com HTML, CSS e JS vanilla juntos). Não há build nem dependências locais.
  Bibliotecas via CDN: `@supabase/supabase-js@2` e `pdf.js`.
- Cada tela é uma `section` (`#sec-<nome>`) renderizada por funções `render<Tela>()`. As rotas e os breadcrumbs ficam em `BREADCRUMBS`.
- **Persistência:** todo o estado fica num objeto JS `db`, salvo como **um único JSON** na linha `id = 1` da tabela
  `company_data` do Supabase (`loadDB()` / `saveDB()`). Coleções principais: `empresa`, `frota`, `locatarios`, `clientes`,
  `contratos`, `propostas`, `notasDebito`, `declaracoesFaturamento`, `lancamentosBancarios`, `planoDeContas`, `nextIds`.
  - Ao adicionar coleções ou campos, atualize `initDefaultData()` **e** a migração em `ensureSchemaV2()`, porque o banco já existe.
  - Gravação com proteção contra sobrescrita (desde 01/12/2026): `saveDB()` só grava se `updated_at` ainda for a versão
    conhecida (`dbVersion`); se outro usuário gravou antes, `mesclarDB()` junta base/local/remoto por registro (`id`) e
    por campo, e a gravação é refeita. Conflito no mesmo campo ou colisão de id: prevalece o gravado e o usuário é avisado.
    `sincronizarComServidor()` busca alterações a cada 20 s nas telas de `SECOES_ATUALIZAVEIS`. Nunca grave em
    `company_data` por fora de `saveDB()`, e não guarde referências a objetos de `db` entre interações (o `db` pode ser trocado).
  - **Histórico de quem alterou (desde 03/12/2026):** `registrarAlteracoes()` roda no início de `gravarComVerificacao()`,
    compara `db` com `dbBase` e carimba `alteradoPor/alteradoEm` (e `criadoPor/criadoEm`) nos registros alterados,
    além de acrescentar linhas em `db.auditoria` (180 dias, máx. 2.000), exibidas em Configurações → Histórico de Alterações
    (só admin). O merge não trata os campos de `CAMPOS_AUDITORIA` como conflito. Campos novos vazios (migração) não contam.
- **NFS-e (etapa 1, desde 03/12/2026):** registro manual da NFS-e emitida no Emissor Nacional (nº, data, chave),
  NCM na frota (botão "Importar NCM" lê CSV Patrimônio;NCM, que fica fora do repo) e resumo para copiar no Emissor.
  A etapa 2 (emissão automática) foi adiada: o volume é de 2 a 10 notas por mês.
- **Login:** Supabase Auth (e-mail e senha). Os perfis ficam na tabela `profiles` (`admin` | `operacional`).
  O perfil operacional não vê as seções em `RESTRICTED_SECTIONS_OPERACIONAL` (restrição só de interface).
  - O auto-cadastro foi removido da tela em 23/11/2026. Novos usuários são criados no painel do Supabase
    (Authentication → Users → Add user). No primeiro login, o sistema cria o profile como `operacional`.

## Deploy
- **Produção:** GitHub Pages servido direto da branch `main` deste repositório → https://jfasj.github.io/centerloc/
  **Todo push em `origin main` vai para produção imediatamente.**
- **Teste (desde 01/12/2026):** repositório `jfasj/centerloc-teste` (remote `teste`), GitHub Pages da sua `main`
  → https://jfasj.github.io/centerloc-teste/ (faixa laranja "AMBIENTE DE TESTE").
  - **Rotina:** commit → `git push teste HEAD:main` → o usuário confere no teste → só então `git push origin main`.
  - O ambiente é decidido pela URL (`AMBIENTE_PRODUCAO` em `index.html`): só `jfasj.github.io/centerloc/` usa a linha
    `company_data` **id=1**; qualquer outro endereço (teste, localhost) usa a **id=2**. No 1º acesso o teste copia a
    produção; o botão "Recopiar dados da produção" refaz a cópia. Os logins são os mesmos. O histórico
    `company_data_history` é gravado só pela produção.
  - Não existe um 2º projeto Supabase porque o plano free já está no limite (rancho + centerloc).
- Localmente (`python -m http.server`) o sistema também usa a linha de teste (id=2), nunca a produção.

## ⚠️ O repositório é PÚBLICO
- Nunca commite dados internos da empresa (frota com valores, clientes, pesquisas de preço, planilhas).
- Pesquisas e relatórios ficam no repositório **privado** `jfasj/centerloc-pesquisas`
  (pasta irmã `../centerloc-pesquisas`). `reports/` e `research_notes/` estão no `.gitignore`.
- A chave `sb_publishable_…` no código é pública por design. A proteção dos dados depende das policies RLS no Supabase.

## Outras pastas
- `SPRINTS/`: especificações das sprints 1 a 7 (v1.0 concluída em 09/2026). Hoje as evoluções são feitas direto, sem sprint.
- `stitch_centerloc_rental_management_system/`: mockups das telas (HTML e PNG), usados como referência visual e design system.

## Convenções
- Interface, código de negócio e mensagens de commit em português.
- Escape de HTML com `esc()` em tudo que vem do usuário (já houve correção de XSS armazenado).
- Documentos de impressão A4 (contrato, proposta, nota, declaração, relatório gerencial) têm funções `render*A()` próprias.
