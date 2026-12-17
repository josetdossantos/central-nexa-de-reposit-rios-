# Modelo de trabalho e governança

## Objetivo

Permitir que os projetos avancem em paralelo no planejamento, pesquisa e documentação, sem confundir seus códigos, dados, permissões ou critérios de conclusão.

## Camadas

1. **MEF — governança:** prioridades, supervisão humana, registro de decisões, auditoria e análise de riscos.
2. **Projetos independentes:** NEXA INTERCONECT, NEXORA, Ninja Shobu, PRATIQUE, VISORUM e módulos associados.
3. **Serviços compartilháveis:** somente capacidades genéricas, com interfaces documentadas, controle de acesso e aprovação.
4. **Ambientes de execução:** ferramentas locais ou em nuvem, isoladas por projeto e com credenciais próprias.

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

## Prioridade de execução

A sequência inicial de entregas deve considerar dependências, proximidade de um teste demonstrável, risco e benefício. Planejamento e pesquisa dos demais projetos podem continuar paralelamente, sem declarar que todos estão sendo implementados simultaneamente.

## Ambiente mobile-first e cloud-first

O telefone é interface de administração e dispositivo de teste, não estação de compilação pesada. Preferir:
- edição web e revisão de código;
- CI em nuvem para testes e builds;
- arquivos grandes em armazenamento de nuvem com backup;
- Git como fonte oficial do código;
- artefatos de build identificados por versão e hash.

O dispositivo Android principal não deve receber builds experimentais por cima de versões estáveis.
