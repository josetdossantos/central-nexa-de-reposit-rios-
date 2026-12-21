# TEST_REGISTER — Registro de validação

**Atualizado:** 2026-12-20

Este documento distingue testes declarados pelos projetos de testes executados e observados nesta revisão da central.

| Projeto | Evidência disponível | Resultado nesta revisão | Próxima verificação |
|---|---|---|---|
| Central de Repositórios | Leitura de README e quatro documentos; consulta de repositórios e branch | Documentos existentes foram lidos; branch de trabalho criada. Não houve execução de testes de software porque esta entrega é documental | Verificar links, estrutura e conteúdo após commits; revisão de PR |
| NEXA INTERCONECT | README da main declara nove testes automatizados e workflow CI | Não executados nesta revisão | Consultar último workflow e reproduzir testes no commit atual |
| NEXORA / Nextory | README descreve testes automatizados e CI | Não executados nesta revisão | Consultar workflow, commit e logs atuais |
| NINJA-SHOBU | README da main declara cinco testes headless aprovados no estado documentado | Não executados nesta revisão; resultado é uma declaração documental do repositório | Consultar workflow atual, commit e evidência Android em dispositivo |
| NEXIRA | Repositório/implementação não confirmado | Não testável nesta revisão | Localizar fonte canônica e especificação |
| PRATIQUE | Repositório/implementação não confirmado | Não testável nesta revisão | Localizar fonte canônica |
| VISORUM | Repositório/implementação não confirmado | Não testável nesta revisão | Localizar fonte canônica |
| NEXA-FI | Conceito proposto | Não testável; sem implementação confirmada | Requisitos e prova de conceito autorizada |
| Universo de mangá e anime | Fonte canônica não confirmada | Não testável nesta revisão | Localizar bíblia narrativa e materiais versionados |
| MEF | Método organizacional descrito | Não testável como software; sistema próprio não confirmado | Definir requisitos de eventual sistema |

## Evidência mínima obrigatória

Para cada teste registrar:
- repositório, branch e commit SHA;
- workflow ou comando exato;
- data/hora e ambiente;
- resultado completo (passou/falhou/cancelado);
- artefatos e logs verificáveis;
- limitações e falhas conhecidas.

## Vocabulário

- **Declarado:** informação registrada no README ou documentação do projeto.
- **Configurado:** workflow ou script existe; não prova execução.
- **Executado:** há registro de execução identificável.
- **Aprovado:** execução terminou com sucesso e evidência consultável.
- **Validado em dispositivo:** instalação e execução observadas no aparelho-alvo, com modelo/Android/build documentados.

Não converter "declarado" ou "configurado" em "aprovado".
