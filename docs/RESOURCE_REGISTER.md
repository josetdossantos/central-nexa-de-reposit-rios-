# Inventário de recursos e ambiente

Este inventário registra somente recursos gerais e não sensíveis. Não inserir identificadores de conta, endereços pessoais, tokens, senhas, chaves ou dados privados.

## Condições de trabalho confirmadas
- Dispositivo principal: Motorola Moto G04s, Android 14.
- Acesso a computador: não disponível no momento.
- Armazenamento desejado: GitHub e nuvem.
- Orçamento: priorizar alternativas gratuitas; qualquer despesa requer autorização.
- Estado informado em 2026-12-17: celular funcionando normalmente.

## Papéis dos recursos

| Recurso | Uso principal | Regra |
|---|---|---|
| GitHub | Código-fonte, histórico, revisão e releases | Fonte oficial do código |
| Armazenamento em nuvem | Backups e arquivos grandes | Não substituir Git nem manter segredos em pastas públicas |
| Android | Administração e testes em aparelho real | Preservar estabilidade; sem root ou mudanças arriscadas |
| CI em nuvem | Testes automatizados e builds compatíveis | Conferir logs, artefatos, versão e hashes |
| ChatGPT | Pesquisa, planejamento, análise e apoio à produção | Não presumir execução autônoma contínua |

## Organização sugerida de arquivos na nuvem

- MEF/ — documentos públicos e privados separados.
- NEXA-INTERCONECT/ — documentação, exportações e backups.
- NEXA-FI/ — pesquisas, requisitos e testes.
- NEXORA/ — documentação e artefatos.
- PRATIQUE/ — conteúdos e materiais de aprendizagem.
- VISORUM/ — referências visuais e protótipos.
- NINJA-SHOBU/ — builds, assets e backups.

## Política de backup

- Manter o código no GitHub e cópia periódica dos repositórios importantes.
- Manter arquivos grandes e artefatos de teste na nuvem, com versão e data.
- Verificar se a cópia pode ser aberta/restaurada; upload concluído não prova backup válido.
- Nunca armazenar segredos em repositórios públicos.
- Antes de substituir qualquer arquivo estável, preservar a versão anterior e obter aprovação.

## Próxima verificação

Identificar o serviço de nuvem já disponível e seus limites gratuitos antes de recomendar migração ou novas instalações. Não é necessário instalar aplicativo adicional para esta etapa.
