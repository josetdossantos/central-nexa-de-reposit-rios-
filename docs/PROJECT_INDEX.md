# PROJECT_INDEX — Índice e situação dos projetos

**Última revisão documental:** 2026-12-20.  
**Regra:** estado do projeto não é sinônimo de estado do repositório. O índice separa referências observadas, declarações existentes e validação ainda pendente.

## NEXA INTERCONECT
- **Repositório:** https://github.com/josetdossantos/nexa-interconect-
- **Referência observada:** README da branch `main`.
- **Conteúdo declarado pelo repositório:** fundação documental; policy engine de referência em `src/policy-engine.mjs`; nove testes automatizados; workflow de CI.
- **Evidência adicional:** branch `feature/nexira-local-sqlite-mvp-0.1` contém implementação local NEXIRA em Python/SQLite, documentação de implementação e PR #1 em draft. Execuções GitHub Actions observadas em 2026-12-20 passaram para NEXA Core CI e NEXIRA local SQLite tests nessa branch.
- **Estado no índice:** em desenvolvimento (fundação NEXA + MVP local NEXIRA isolado em branch).
- **Não afirmar:** serviço de produção, identidade/autorização completa ou ecossistema integrado.
- **Pendências de auditoria:** revisar segurança da implementação SQLite NEXIRA (banco local sem criptografia em repouso; identidade/ator não autenticado; ciclo de chaves incompleto), reconciliar contagem de testes entre documentação e CI, conferir PR #1 e inventário completo de módulos.

## NEXORA
- **Repositório:** https://github.com/josetdossantos/Nextory
- **Nome histórico:** Nextory; README atual identifica o projeto como NEXORA.
- **Conteúdo declarado pelo repositório:** arquitetura, núcleo executável de permissões, gateway, auditoria, testes e protótipo Android Kotlin/WebView.
- **Estado no índice:** em desenvolvimento (protótipo).
- **Limitações declaradas:** sem identidade de produção, consentimento autenticado, persistência de permissões ou execução isolada de produção; aplicativo Android requer verificação de CI e dispositivo.
- **Pendências de auditoria:** verificar branch canônica, commit, testes, workflows e situação de PRs. Não renomear repositório sem decisão explícita.

## NEXIRA
- **Repositório:** `https://github.com/josetdossantos/nexa-interconect-`; branch `feature/nexira-local-sqlite-mvp-0.1`; PR #1 em draft.
- **Contexto documental:** identidade persistente, memória episódica/semântica/de preferências, continuidade, proveniência e separação entre fatos, inferências e opiniões.
- **Implementação identificada:** protótipo local Python/SQLite com espaços, consentimento, hashes/proveniência, status epistemológico, FTS, correções versionadas, revogação, purge, export/import e backup/restauração cifrados.
- **Validação observada:** workflow NEXIRA local SQLite tests passou; a documentação registra 17/17 em Python 3.10 e 17/17 em Python 3.12. A implementação continua alpha e não é adequada a dados pessoais sensíveis.
- **Limites:** banco SQLite ativo sem criptografia em repouso; IDs de ator não são autenticação; escopos de consentimento e ciclo de chaves incompletos; sem Android, cloud sync ou conectores.
- **Estado no índice:** MVP local em desenvolvimento e branch isolada; não é serviço de produção.
- **Pendência:** revisar PR, reconciliar contagem da suíte (status informa 21 testes, CI relata 17 por versão) e manter bloqueio de dados sensíveis.

## NINJA-SHOBU
- **Repositório:** https://github.com/josetdossantos/NINJA-SHOBU (privado; acesso restrito).
- **Conteúdo declarado no README da branch `main`:** projeto Godot 4.5.1, cena 3D, ciclo de combate, sistemas de RPG, salvamento JSON e cinco testes headless. O README registra que os cinco testes passaram no estado nele documentado.
- **Estado no índice:** em desenvolvimento.
- **Evidência adicional:** branch `feature/visual-integration-3d-0.1` apresenta README atualizado e CI Godot concluída com sucesso em 2026-12-17 (7 testes headless declarados no README). A cena inclui Vila do Vale e personagem humanoide procedural provisório.
- **Limitações declaradas:** personagem visual provisório, não arte final; APK de depuração não é release; a CI verde da branch de integração visual não prova APK instalado nem execução em aparelho real. A branch `recovery/enemy-world-integration-0.6` e as PRs de recuperação permanecem separadas.
- **Pendências de auditoria:** conferir commit e workflow atuais, branch de recuperação ativa, integração do mundo e evidência de execução em dispositivo. Não substituir APK estável por build experimental.

## PRATIQUE
- **Repositório/fonte canônica:** ainda não confirmada. Artefatos de trabalho identificados em `josetdossantos/Nextory`, branch `release/visorum-0.1-independent`, diretório `03-PRATIQUE-VISORUM/`; PR #38 aberta como draft.
- **Papel:** aprendizagem prática e desenvolvimento de competências, com slogan "Pois a prática leva à perfeição".
- **Estado no índice:** base documental e proposta identificadas; conteúdo técnico de trabalho compartilhado com VISORUM, sem produto operacional validado.
- **Limite:** não representa parceria, aprovação, vínculo ou iniciativa oficial da PRATIKA. Não usar marca, material interno ou dados reais sem autorização.
- **Pendência:** separar e consolidar fonte canônica do PRATIQUE, confirmar escopo e inventariar conteúdo/versões/testes.

## VISORUM
- **Repositório/fonte canônica:** ainda não confirmada. Protótipo de trabalho localizado em `josetdossantos/Nextory`, branch `release/visorum-0.1-independent`, diretório `03-PRATIQUE-VISORUM/prototype/`; PR #38 aberta como draft.
- **Papel:** organização, visualização e utilização de informações, priorizando funções locais/offline.
- **Estado no índice:** protótipo offline identificável (catálogo, três unidades, quiz, progresso de sessão, rascunhos e exportação JSON); quatro testes unitários próprios aprovados na execução observada.
- **Limites:** sem backend, login, banco, sincronização ou persistência; não é produto implantado. CI global da branch falhou por import ausente no módulo `services/build-orchestrator` (15/16 testes globais passaram); testes manuais e validação móvel/acessibilidade permanecem pendentes.
- **Pendência:** consolidar fonte canônica, corrigir/segregar o bloqueio preexistente da suíte global e executar validação manual antes de qualquer release.

## NEXA-FI
- **Natureza:** projeto independente integrado ao ecossistema NEXA, conforme a especificação atual.
- **Repositório/fonte canônica:** não confirmado.
- **Primeira etapa obrigatória:** recuperar e documentar a definição original do projeto.
- **Estado no índice:** planejado; escopo funcional ainda não validado.
- **Regra:** não presumir que seja projeto de conectividade, carteira, banco, pagamentos ou qualquer outro produto financeiro/tecnológico sem evidência da definição original.
- **Próximo passo:** consultar documentos e conversas de origem disponíveis; registrar a definição literal, proveniência e lacunas antes de propor arquitetura.

## Universo de mangá e anime
- **Repositório/fonte canônica:** não confirmado.
- **Papel:** universo narrativo original compartilhado entre mangá, anime e, quando aplicável, jogos.
- **Princípio:** mangá como fonte narrativa inicial; adaptações devem preservar cronologia, personagens, regras do mundo e continuidade.
- **Estado no índice:** não verificado quanto à implementação técnica.
- **Pendência:** definir arquivo mestre de continuidade, bíblia narrativa, cronologia, personagens e controle de versões antes de declarar produção integrada.

## MEF
- **Referência:** governança documental nesta central.
- **Papel:** Centro de gravidade / Medidor Estrutura Familiar; organização, supervisão humana, critérios, decisões e auditoria do conjunto.
- **Estado no índice:** método organizacional definido; sistema próprio não verificado.
- **Limite:** MEF não é autoridade técnica irrestrita nem substitui aprovações humanas.

## Repositórios acessíveis observados nesta revisão

A conexão GitHub apresentou estes repositórios do proprietário:
- `central-nexa-de-reposit-rios-` — público, branch padrão `main`.
- `nexa-interconect-` — público, branch padrão `main`.
- `Nextory` — público, branch padrão `main`.
- `NINJA-SHOBU` — privado, branch padrão `main`.
- `ChatGPT` — público, branch padrão `v2-dev`; relação com os nove projetos desta central não confirmada.

A lista é o conjunto retornado pela conexão instalada, não uma prova de que sejam os únicos repositórios existentes na conta.

## Vocabulário de estado

- **Planejado:** requisito ou ideia sem implementação demonstrada.
- **Em desenvolvimento:** há implementação ou protótipo identificável.
- **Em teste:** versão e ambiente de validação identificados.
- **Validado:** critérios, versão, ambiente e resultados de teste registrados.
- **Pausado:** pausa deliberada documentada.
- **Não verificado:** evidência insuficiente para classificar com segurança.

Um README, protótipo visual, APK compilado ou workflow configurado isoladamente não prova que o produto esteja pronto.
