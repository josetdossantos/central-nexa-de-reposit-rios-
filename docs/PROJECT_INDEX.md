# Índice e situação dos projetos

Este documento é um mapa de alto nível. Situações abaixo refletem somente o que foi observado na documentação disponível durante a organização inicial; não substituem inspeção de código, testes recentes ou validação em dispositivo.

## MEF — governança do ecossistema
- **Papel:** centro de gravidade organizacional, medição da estrutura familiar, supervisão humana, critérios legais, auditoria e priorização.
- **Estado:** estrutura metodológica definida em conversas; implementação como sistema próprio não verificada nesta central.
- **Próximo passo:** documentar requisitos, papéis, fluxo de aprovação, matriz de riscos e painel mínimo.

## NEXA INTERCONECT
- **Repositório:** https://github.com/josetdossantos/nexa-interconect-
- **Papel:** ecossistema modular para conectar pessoas, aplicações, serviços, dados e agentes por interfaces explícitas e auditáveis.
- **Evidência documental observada:** README descreve fundação documental, policy engine de referência, nove testes automatizados e CI. Isso não equivale a um produto completo ou serviço de produção.
- **Próximo passo:** revisar STATUS.md, roadmap, arquitetura, segurança e testes diretamente no repositório.

## NEXA-FI
- **Repositório de referência:** NEXA INTERCONECT.
- **Papel proposto:** módulo de conectividade resiliente: descoberta de redes autorizadas, economia de dados, integração de conectividade licenciada e comunicação local/offline quando suportada.
- **Estado:** conceito e nome de trabalho; não implementado.
- **Limites:** não promete acesso gratuito a redes privadas, não contorna autenticação de operadoras e depende de hardware, cobertura, contratos e regras aplicáveis.
- **Próximo passo:** requisitos e estudo de viabilidade Android, começando sem alterações no aparelho.

## NEXORA (repositório historicamente chamado Nextory)
- **Repositório:** https://github.com/josetdossantos/Nextory
- **Papel:** plataforma de engenharia de software, diagnóstico, testes e recuperação assistida.
- **Evidência documental observada:** README descreve arquitetura e protótipo Android Kotlin/WebView, núcleo de permissões e auditoria, e testes. Não é produto final.
- **Próximo passo:** conferir nome canônico, escopo, estado da implementação e roadmap.

## Ninja Shobu
- **Repositório:** https://github.com/josetdossantos/NINJA-SHOBU
- **Papel:** RPG de ação 3D independente.
- **Evidência documental observada:** README descreve projeto Godot 4.5.1, sistemas de combate/RPG e cinco testes automatizados aprovados no estado documentado. O personagem visual é provisório; APK requer validação em aparelho real.
- **Próximo passo:** revisar workflow/commit atual, arte, integração de mundo e teste real no Android sem substituir builds estáveis.

## PRATIQUE
- **Papel:** aprendizagem prática e desenvolvimento de competências.
- **Estado:** projeto conhecido; repositório e estado técnico atual ainda não confirmados nesta central.
- **Próximo passo:** localizar repositório/fonte canônica e inventariar entregas existentes.

## VISORUM
- **Papel:** projeto de experiência e tecnologia visual.
- **Estado:** projeto conhecido; repositório e estado técnico atual ainda não confirmados nesta central.
- **Próximo passo:** localizar repositório/fonte canônica e inventariar entregas existentes.

## Regras de status

Use somente estes estados:
- **Planejado:** ideia ou requisito ainda sem implementação demonstrada.
- **Em desenvolvimento:** existe trabalho de implementação identificável.
- **Em teste:** há uma versão identificada sendo validada.
- **Validado:** critérios e resultados de teste registrados, com ambiente e versão.
- **Pausado:** sem avanço ativo por decisão explícita.
- **Não verificado:** informação insuficiente para afirmar outro estado.

Nunca inferir que uma aplicação está pronta a partir de documentação, protótipo visual, workflow verde ou APK compilado isoladamente.
