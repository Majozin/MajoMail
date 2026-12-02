# Handoff MajoMail

Atualizado: 2026-12-02.

## Estado
- Repositório confirmado: https://github.com/Majozin/MajoMail, fork público de hieunc229/mailflare.
- Base main: 4bfd81436d2c5ef647ab6160c5ce85db63239376, package.json 0.5.7.
- Projeto aprovado pelo proprietário para uso pessoal, não comercial.
- Mailflare original continua em produção. Envio via SMTP externo e recebimento via Cloudflare Worker, criação automática de rotas e MFA já validados pelo proprietário. Backups definitivos aguardam novo SSD.
- Esta etapa apenas documenta; nenhum código funcional, produção, pipeline ou credencial foi modificado.
- Auditoria estática concluída parcialmente: ver AUDIT.md; build/testes/deploy não realizados.

## Retomada
1. Ler este arquivo, ROADMAP.md, AUDIT.md, AGENTS.md e CLAUDE.md.
2. Conferir git status, branches, HEAD e remotes; não resetar ou sobrescrever trabalho existente.
3. Configurar upstream oficial se ausente e registrar divergência. Não sincronizar de forma destrutiva.
4. Revisar checks.yml, docker-image.yml e deploy-update.yml; workflows originais possuem condicionais ou pressupostos do upstream. Não habilitar deploy automático.
5. Executar baseline local/CI: Node 22, npm ci, npm run db:bundle, npm run lint, npx tsc --noEmit, node --test tests/*.test.mjs, npm run build:node; testar Docker e DB isolado conforme documentação.
6. Registrar logs, resultado e falhas antes de mudar funcionalidades. Revisar cada override de decisão original com aprovação específica.
7. Priorizar projeto e testes da fila persistente e política local de recursos; não modificar licenças oficiais ou serviços externos.

## Regras operacionais
- Sem segredos ou dados de produção no Git. Usar valores fictícios em exemplos.
- Atualizar documentação e handoff em cada fase.
- Commits pequenos, revisão por PR; não considerar check pulado como sucesso.
- Não alterar a instalação Mailflare atual, nem copiar dados ou tokens para testes sem autorização explícita.
