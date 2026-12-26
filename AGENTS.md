<!-- BEGIN gerado -->
# AGENTS.md — axuz_office_ds

Espelho de fonte e releases do editor de documentos (ONLYOFFICE Docs CE modificado, AGPL-3.0).
Stack: scripts Bash e receita de build. Repositório público.

## Comandos (a partir da raiz deste repo)
- Gate AGPL: `bash check-agpl-notices.sh --self-check` e `bash check-agpl-notices.sh`

## Regras que mais quebram
- Git: `git add <paths que você escreveu>`. Vetado `-A`, `.`, `-u`, `--no-verify`.
- O que já aparecia em `git status` antes de você é trabalho alheio: não edite nem stageie.
- Repositório público: nenhum segredo, host, credencial ou detalhe de infraestrutura privada.
- Nunca publique release, tag ou deploy sem pedido explícito do dono.
- Espelho de fonte AGPL-3.0: preserve avisos de licença e termos adicionais.
- Não versione binários nem artefatos de build.

## Leia antes
`README.md`.
<!-- END gerado -->
