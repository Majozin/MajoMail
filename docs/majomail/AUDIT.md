# Auditoria inicial — 2026-12-02

Base: Mailflare 0.5.7, commit 4bfd81436d2c5ef647ab6160c5ce85db63239376. Análise estática, sem executar builds, testes ou deploy. Não há confirmação de equivalência binária com a imagem de produção.

| Área | Evidência no código | Resultado |
| --- | --- | --- |
| Licença | LICENSE | AGPL-3.0; revisar dependências, marcas e avisos de terceiros antes de distribuir |
| Recursos comerciais locais | src/lib/licenses/service.ts, src/lib/licenses/types.d.ts | Branding, administração de contas, compartilhamento, limites e encaminhamento possuem controles locais; definir política independente sem falsificar licenças oficiais |
| Serviço externo | src/lib/licenses/paymug.ts | Validação comercial via Paymug; não assumir direito de acesso aos serviços externos |
| Contas | src/app/api/accounts/ | APIs implementadas |
| Caixas e aliases | src/app/api/mailboxes/, src/lib/mailboxes/ | Caixas pessoais e aliases existentes; compartilhamento requer autorização; preservar RBAC |
| IA e MCP | docs/email-assistant-and-mcp.md, src/app/api/agent/mcp-keys/route.ts | Disponíveis sem exigir fork; permissões por caixa, aprovação de envio, modelos OpenAI-compatible |
| Fila Docker | server/runtime/queue.ts, server/runtime/env.ts, docs/deploy-docker.md | InProcessQueue usa timers em RAM; reinícios podem perder trabalhos pendentes |
| Atualização Docker | src/lib/update/auto-update.ts, docs/deploy-docker.md | Atualizador interno não executa no runtime Node; usar processo externo controlado |
| CI | .github/workflows/checks.yml, docker-image.yml | Jobs condicionados ao repositório original; adaptar separadamente antes de confiar em checks |
| DAV | src/lib/dav/handler.ts, docs/security.md | Descoberta CalDAV/CardDAV apenas (OPTIONS/PROPFIND), sincronização não concluída |
| JMAP | src/lib/jmap/, docs/api.md | Implementado; testar clientes e capacidades |
| Anexos | docs/security.md | Filtros de risco, sem antivírus integrado |
| Backups | docs/usage/admin-backups.md | Backup nativo cobre registros, não todos os blobs |
| Clientes nativos | árvore do repositório | APIs mobile presentes; nenhum projeto nativo identificado nesta árvore |

A árvore analisada contém 339 arquivos .mjs em tests/. Isso não significa testes executados ou aprovados.

## Riscos principais
Perda de trabalhos pendentes, autorização cruzada entre caixas, vazamento de dados por IA/MCP, duplicação de envio em retries, migrations irreversíveis e perda de compatibilidade com upstream. Validar dependências e licença por componente. O uso não comercial não dispensa obrigações AGPL; seção 13 prevê oferta do código correspondente a usuários remotos.
