# Inventário de recursos e ambiente

Este inventário registra somente recursos gerais e não sensíveis. Não inserir identificadores de conta, endereços pessoais, tokens, senhas, chaves, dados pessoais ou estados privados de dispositivos.

## Condições de trabalho
- Preferência por ferramentas gratuitas e tecnologias abertas.
- Acesso móvel como contexto de uso; evitar depender de computador local.
- GitHub como referência de código, histórico e revisão.
- Qualquer despesa, contratação ou contato externo exige autorização específica; não faz parte desta central.

## Papéis dos recursos

| Recurso | Uso principal | Regra |
|---|---|---|
| GitHub | Código-fonte, histórico, revisão, branches e releases | Fonte oficial do código |
| CI em nuvem | Testes e builds reproduzíveis | Conferir logs, commit, artefatos e hashes |
| Armazenamento em nuvem | Backups e arquivos grandes | Não substituir Git nem armazenar segredos em locais públicos |
| Dispositivo Android | Administração e testes reais | Preservar estabilidade; sem root ou mudanças arriscadas |
| ChatGPT | Pesquisa, planejamento, análise e apoio à documentação | Não presumir execução autônoma contínua |

## Organização documental
- A central contém índices, políticas, catálogo e evidências não sensíveis.
- Cada projeto mantém documentação técnica detalhada no próprio repositório.
- Arquivos privados, dados pessoais e credenciais ficam fora da central pública.
- Artefatos binários devem apontar para releases/artefatos identificados, sem cópias não rastreáveis.

## Política de backup
- Manter código no GitHub e cópia periódica dos repositórios importantes.
- Manter arquivos grandes e artefatos de teste em armazenamento apropriado, com versão e data.
- Verificar se a cópia pode ser aberta/restaurada; upload concluído não prova backup válido.
- Nunca armazenar segredos em repositórios públicos.
- Antes de substituir qualquer arquivo estável, preservar a versão anterior e obter aprovação.

## Limitações do inventário
A conexão GitHub consultada retorna apenas repositórios dentro do escopo de instalação e permissões disponíveis. Ausência de um projeto nessa lista não prova inexistência de repositório em outro espaço, conta ou serviço.
