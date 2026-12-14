# ✅ Finalizando SaaS

> Seu sistema funciona. Mas está seguro para ir ao ar?

Skill para Claude que revisa um SaaS ou sistema web antes da publicação. Ela verifica **20 itens de segurança**, corrige o que for seguro e entrega um relatório com evidências e um veredito.

## Para quem é

- **Desenvolvedores:** revisão antes do deploy.
- **Estudantes e professores:** roteiro prático de segurança web.
- **Consultores e gestores:** relatório com explicação em linguagem simples para o cliente.

## Como funciona

| Fase | O que acontece |
|------|----------------|
| 1. Mapear | Identifica stack, perfis de usuário, rotas, tabelas e dados sensíveis |
| 2. Verificar | Confere os 20 itens no código, na configuração ou em testes |
| 3. Corrigir | Corrige uma falha por vez e pede confirmação para ações arriscadas |
| 4. Relatar | Entrega tabela, plano de ação e veredito |

## O checklist

| Segredos e banco | Acesso e sessão |
|------------------|-----------------|
| 1. Esconder chaves de API | 6. Autenticação no servidor |
| 2. Limpar segredos do Git | 7. Travar acesso aos logs |
| 3. Usar a chave pública do banco | 8. Bloquear adulteração de campos |
| 4. Ativar RLS | 9. Proteger cookies de sessão |
| 5. Criptografar dados sensíveis | 10. Hash de senhas |
| | 11. Limitar tentativas de login |
| | 12. Proteção contra bots |

| Entradas e saídas | Infraestrutura |
|-------------------|----------------|
| 13. Parametrizar queries | 18. Headers de segurança |
| 14. Validar entradas | 19. Forçar HTTPS |
| 15. Escapar conteúdo do usuário | 20. Escanear dependências |
| 16. Restringir upload de arquivos | |
| 17. Enxugar respostas de API | |

**Complementares:** backup, LGPD, monitoramento, pagamentos, separação de ambientes e plano de reversão.

## Instalação

### Opção A: Claude (web ou app)

É necessário ter a execução de código ativada. Em contas de equipe, o administrador pode precisar liberar as skills.

1. Baixe este repositório (**Code → Download ZIP**) e descompacte.
2. Entre em `skills/` e compacte a **pasta** `finalizando-saas` em um ZIP.
3. No Claude, abra [Customize > Skills](https://claude.ai/customize/skills).
4. Clique em **+ → Create skill → Upload a skill** e envie o ZIP.

### Opção B: Claude Code (todos os seus projetos)

macOS ou Linux:

```bash
git clone https://github.com/RobertKennedyCode/finalizando-saas.git
mkdir -p ~/.claude/skills
cp -r finalizando-saas/skills/finalizando-saas ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/RobertKennedyCode/finalizando-saas.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse finalizando-saas\skills\finalizando-saas "$HOME\.claude\skills\"
```

Depois, no Claude Code, digite `/finalizando-saas`.

### Opção C: Claude Code como plugin (testar sem instalar)

```bash
git clone https://github.com/RobertKennedyCode/finalizando-saas.git
claude --plugin-dir ./finalizando-saas
```

Depois digite `/finalizando-saas:finalizando-saas`.

## Exemplos de uso

```text
Use a skill finalizando-saas neste projeto.
```

```text
Terminei o sistema de matrículas da escola. Revise antes do deploy, sem alterar nada ainda.
```

```text
Verifique apenas os itens 1 a 5 e explique em linguagem simples.
```

## O que você recebe

**Legenda:** ✅ OK · 🔧 Corrigido · ❌ Falha · ⚠️ Não verificado · ➖ Não se aplica

Exemplo ilustrativo:

| # | Item | Gravidade | Status | Evidência | O que fazer |
|---|------|-----------|--------|-----------|-------------|
| 4 | RLS | Crítico | ❌ | Tabela `alunos` sem política | Criar políticas por usuário |
| 19 | HTTPS | Alto | ✅ | `curl -I` mostra redirecionamento | Nada |

**Vereditos:** Pronto para publicar · Publicar com ressalvas · Não publicar

## Segurança no uso

- Teste apenas sistemas seus ou com autorização.
- Prefira ambiente de desenvolvimento, com dados fictícios.
- Revise as correções antes de publicar.
- Este checklist **não substitui** um teste de invasão profissional.

## Estrutura

```text
finalizando-saas/
├── .claude-plugin/plugin.json
├── skills/finalizando-saas/SKILL.md
└── README.md
```

## Autor

**Prof. Robert Kennedy**

**Versão:** 1.0.0

**Última atualização:** dezembro de 2026
