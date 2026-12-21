# Modelo de trabalho e governança

## Objetivo
Permitir que os projetos avancem em paralelo no planejamento, pesquisa e documentação, sem confundir seus códigos, dados, permissões ou critérios de conclusão.

## Camadas
1. **MEF — governança:** prioridades, supervisão humana, registro de decisões, auditoria e análise de riscos.
2. **Projetos independentes:** NEXA INTERCONECT, NEXORA, NEXIRA, NINJA-SHOBU, PRATIQUE, VISORUM, NEXA-FI e universo de mangá/anime.
3. **Serviços compartilháveis:** somente capacidades genéricas, com interfaces documentadas, controle de acesso e aprovação.
4. **Ambientes de execução:** ferramentas locais ou em nuvem, isoladas por projeto e com credenciais próprias.

## Fluxo de cadastro de repositório
1. Confirmar URL oficial e proprietário.
2. Consultar visibilidade, branch padrão e permissões disponíveis.
3. Registrar a origem da informação e a data da consulta.
4. Identificar README, licença, tags/releases, branches e workflows.
5. Separar observações diretas de afirmações feitas pela documentação do próprio projeto.
6. Não inferir que um projeto sem repositório identificado não exista.
7. Atualizar o catálogo por pull request e preservar a trilha de decisão.

## Fluxo para referências e novas ideias
1. Registrar a referência e o projeto relacionado.
2. Identificar fonte, data e finalidade.
3. Separar fatos verificáveis, alegações do fornecedor e hipóteses.
4. Avaliar licença, custo, dependências, privacidade, segurança e compatibilidade.
5. Descrever o que pode ser reaproveitado, adaptado ou substituído.
6. Propor experimento pequeno e reversível.
7. Executar somente após as permissões necessárias.
8. Registrar evidências, limitações e decisão.

## Trabalho paralelo
Pode haver pesquisa, desenho de arquitetura e documentação em várias frentes simultaneamente. Implementações que compartilham recursos devem ser sequenciadas quando houver risco de conflito, dependência técnica ou falta de capacidade de teste.

Não presumir trabalho contínuo em segundo plano. Atividades externas ou agendadas só existem quando uma automação real está configurada e ativa.

## Critérios mínimos para cada entrega
Toda entrega técnica deve registrar:
- projeto e responsável pela aprovação;
- versão, commit e branch;
- objetivo e escopo;
- arquivos alterados;
- dependências e licença;
- testes executados e resultados;
- limitações conhecidas;
- riscos e plano de reversão;
- validação no ambiente real, quando aplicável.

## Segurança e autorização
- Negação por padrão: ausência ou ambiguidade de autorização significa não executar.
- Menor privilégio: cada integração recebe somente o acesso necessário.
- Separação: não compartilhar dados pessoais ou segredos entre projetos sem necessidade e autorização.
- Ações destrutivas, compras, publicação externa, deploy e mudanças em dispositivos exigem aprovação explícita.
- Backups devem preceder alterações relevantes.
- Não instalar APKs desconhecidos nem alterar o sistema do dispositivo principal para acelerar testes.
- Documentação pública não deve conter dados privados, tokens, chaves, informações pessoais ou detalhes operacionais sensíveis.

## Prioridade de execução
A sequência inicial de entregas deve considerar dependências, proximidade de um teste demonstrável, risco e benefício. Planejamento e pesquisa dos demais projetos podem continuar paralelamente, sem declarar que todos estão sendo implementados simultaneamente.

## Ambiente mobile-first e cloud-first
Preferir edição web, revisão de código, CI em nuvem, artefatos identificados por versão/hash e Git como fonte oficial do código. O dispositivo Android principal é ambiente de teste, não estação de compilação pesada. Não exigir instalações ou alterações arriscadas no aparelho para manter a central documental.

## Revisão e integração
- Mudanças na central devem ocorrer em branch própria.
- Abrir pull request para revisão.
- Não fazer merge automático ou forçado.
- A branch principal só recebe mudanças após revisão humana.
- O histórico deve ser aditivo; correções não apagam registros anteriores.
- A política detalhada está em [VERSIONING_POLICY](VERSIONING_POLICY.md).
