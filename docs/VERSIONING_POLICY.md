# VERSIONING_POLICY — Política de versões e integridade

## Objetivo
Preservar versões estáveis, permitir experimentação isolada e manter rastreabilidade entre código, documentação, testes e artefatos.

## Regras
1. Nunca fazer experimento diretamente sobre uma branch estável.
2. Criar branch de trabalho a partir de uma referência identificada.
3. Não forçar push, reescrever histórico, apagar tags ou substituir releases existentes.
4. Não sobrescrever APKs ou outros artefatos estáveis com builds experimentais.
5. Cada release deve identificar versão, commit, branch/tag, data, plataforma, dependências e resultados de teste.
6. Para APK, registrar applicationId, versionName, versionCode, arquitetura, min/target SDK, SHA-256, origem/data do build, resultado de instalação e dispositivo validado.
7. Builds de depuração não são releases de produção.
8. Mudanças documentais nesta central devem passar por revisão antes de integrar à branch principal.
9. Correções no registro histórico devem ser aditivas: registrar correção e motivo, sem apagar a entrada anterior.
10. Não publicar segredos, dados pessoais ou inventários privados.

## Fluxo
1. Identificar branch/commit base e confirmar que os arquivos de destino não serão sobrescritos.
2. Criar branch com nome descritivo.
3. Alterar apenas arquivos do escopo aprovado.
4. Executar verificações apropriadas e registrar evidências.
5. Abrir pull request para revisão.
6. Integrar somente após aprovação humana e checks adequados.
7. Registrar commit integrado, tag/release e evidências.

## Estados de versão
- **Stable:** versão identificada e validada conforme os critérios do projeto.
- **Experimental:** alteração em avaliação, sem substituir stable.
- **Candidate:** versão candidata aguardando validação final.
- **Deprecated:** versão antiga mantida para rastreabilidade, com substituta indicada.
- **Unknown:** evidência insuficiente para classificar.

## Reversão
Antes de mudanças de risco, definir commit de retorno, backup aplicável e passos para restaurar. Se não houver reversão testável, a alteração não deve ser classificada como segura.
