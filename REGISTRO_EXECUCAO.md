cat > REGISTRO_EXECUCAO.md <<'EOF'
# Registro de Execução do Trabalho

Data inicial do registro: 2025-10-28

## Objetivo
Registrar as ações realizadas, comandos executados e instruções para reproduzir o trabalho educativo sobre Criptografia RSA presente neste repositório.

## Ambiente
- Sistema operacional do contêiner: Ubuntu 24.04.2 LTS
- Shell padrão: bash
- Workspace: /workspaces/TrabalhoCriptografiaRSA

## Ações realizadas / Planejadas
1. Revisão do `README.md` (conteúdo educativo sobre RSA) — mantido.
2. Proposta de atualização do `README.md` — fornecida como sugestão.
3. Proposta de arquivo Rust educacional (`src/main.rs`) — conteúdo sugerido, não criado automaticamente.
4. Criação deste arquivo de registro `REGISTRO_EXECUCAO.md`.

## Como reproduzir / comandos principais
# Ver estado do repositório
git status

# Criar branch segura para alterações (recomendado)
git switch -c feat/registro-execucao

# Adicionar o registro e commitar
git add REGISTRO_EXECUCAO.md
git commit -m "docs: adiciona registro de execução do trabalho"

# Enviar a branch para o remoto
git push -u origin feat/registro-execucao

# Alternativa (commit direto na main — certifique-se de fazer pull antes)
git checkout main
git pull --rebase origin main
git add REGISTRO_EXECUCAO.md
git commit -m "docs: adiciona registro de execução do trabalho"
git push origin main
EOF