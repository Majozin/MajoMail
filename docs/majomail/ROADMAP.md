# Roadmap MajoMail

## F0 — Fundação
- [x] Aceite do conceito e criação do fork.
- [x] Auditoria estática inicial e registro de evidências.
- [ ] Aprovar documentação inicial, revisar políticas de decisões em AGENTS.md.
- [ ] Clonar e configurar upstream; preservar histórico.
- [ ] Executar baseline de build, lint, typecheck, testes e smoke PostgreSQL em ambiente isolado.
- [ ] Revisar dependências, licenças, segurança e CI; registrar evidências.

## F1 — Identidade e funcionalidades
- [ ] Definir identidade MajoMail, pt-BR padrão e demais idiomas opcionais.
- [ ] Propor política local de recursos para código AGPL, separada de serviços comerciais. Documentar e obter aprovação de cada override exigido por AGENTS.md antes da edição.
- [ ] Preservar autenticação, MFA, RBAC, escopos de API/MCP, aprovação de envio e isolamento entre contas.
- [ ] Testar contas, caixas pessoais/compartilhadas, aliases, encaminhamento e limites administrativos.

## F2 — Confiabilidade (prioridade crítica)
- [ ] Projetar fila persistente para runtime Node/PostgreSQL, com avaliação de alternativa existente no upstream.
- [ ] Definir estados, leases, backoff, dead-letter, idempotência, recuperação e proteção de payloads sensíveis.
- [ ] Persistir antes de confirmar recebimento; reconciliar jobs órfãos e impedir perda silenciosa de mensagens.
- [ ] Tratar ambiguidades de envio SMTP: não prometer exactly-once; definir recuperação sem duplicação indevida.
- [ ] Testar crash/restart durante entrada, envio, agendamento e IA.
- [ ] Healthchecks reais, métricas de backlog e alertas sem conteúdo sensível.
- [ ] Se houver mudança de schema, manter migrations dos três dialetos, bundles e listas de backup, conforme AGENTS.md.

## F3 — CI e distribuição
- [ ] Adaptar checks do fork, impedir publicação/deploy em PRs e manter permissões mínimas.
- [ ] Rodar CI de baseline e verificar logs; executar builds Docker e smoke PostgreSQL.
- [ ] Publicar GHCR com versão e SHA imutável; latest apenas após validação.
- [ ] Atualizador externo sem socket Docker no aplicativo; backup, validação e rollback com dados compatíveis.

## F4 — Homologação
- [ ] Container, DB, armazenamento, credenciais, domínio/relay e regras separados; nenhuma escrita em produção.
- [ ] Testar entrega real em ambiente dedicado, aliases, rotas, autenticação, permissões, JMAP, MCP, backup e restauração.
- [ ] Testar reboot, falha de rede e recuperação.
- [ ] Aprovação explícita antes de migração. Aguardar SSD para backups definitivos e migração de armazenamento.

## F5 — Expansão
- [ ] IA local e MCP com permissões mínimas; validar compatibilidade de ferramentas.
- [ ] DAV completo, antivírus opcional e experiência PWA.
- [ ] Avaliar clientes nativos e atualizações próprias; não presumir código nativo disponível.
