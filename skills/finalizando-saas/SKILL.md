---
name: "finalizando-saas"
description: "Checklist de segurança com 20 itens para revisar um SaaS ou sistema web ao finalizar, antes de publicar, fazer deploy ou entregar ao cliente."
---

# Finalizando SaaS

Revisão de segurança e prontidão antes de publicar ou entregar um sistema. Use quando o usuário disser que terminou o sistema, que vai fazer deploy, entregar ao cliente, ou pedir para "finalizar o SaaS".

Objetivo: encontrar falhas, corrigir o que for seguro e mostrar, com evidências, se o sistema pode ir para o ar.

## Exemplo de pedido

"Terminei o sistema. Use a skill finalizando-saas antes do deploy."

## Como trabalhar

### Fase 1: Mapear
Antes de verificar, descubra e registre:
- Stack: front, back, banco, autenticação, armazenamento, hospedagem.
- Perfis de usuário (ex.: visitante, usuário, administrador) e se há várias organizações (multi-tenant).
- Rotas, funções de servidor, tabelas e buckets de arquivos.
- Dados pessoais e sensíveis tratados e integrações externas (pagamento, e-mail, IA).

### Fase 2: Verificar
Percorra os 20 itens. Não presuma: procure a evidência no código, na configuração ou em um teste.

### Fase 3: Corrigir
Corrija uma falha por vez, das críticas para as leves. Depois de cada correção, teste se o sistema continua funcionando.

Peça confirmação antes de: trocar ou revogar chaves, reescrever o histórico do Git, alterar banco ou ambiente de produção, apagar dados.

Teste apenas em sistemas do próprio usuário, de preferência em desenvolvimento ou homologação, com dados fictícios.

### Fase 4: Relatar
Entregue o relatório no formato do final.

## Checklist

### Bloco A: Segredos e banco de dados

#### 1. Esconder as chaves de API (crítico)
- **Risco:** terceiros usam sua chave, geram custos ou acessam dados.
- **Verificar:** procure chaves no código e no bundle gerado. Confira variáveis com `NEXT_PUBLIC_` ou `VITE_`, que vão para o navegador.
- **Corrigir:** mova o segredo para variável de ambiente no servidor e faça a chamada externa pelo back-end.
- **Comprovar:** nova busca no bundle sem resultados.

#### 2. Limpar os segredos do Git (crítico)
- **Risco:** apagar o arquivo não remove o segredo do histórico.
- **Verificar:** `gitleaks git .` no histórico inteiro. Confira se `.env` está no `.gitignore`.
- **Corrigir:** primeiro troque a chave vazada. Depois, com autorização, limpe o histórico (`git filter-repo`). Crie um `.env.example` sem valores reais.
- **Comprovar:** nova varredura limpa.

#### 3. Usar a chave pública do banco (crítico)
- **Risco:** a chave administrativa ignora todas as regras de acesso.
- **Verificar:** procure `service_role`, chaves secretas e strings de conexão no front.
- **Corrigir:** no cliente, apenas a chave pública (anon/publishable). A chave administrativa fica só no servidor.
- **Comprovar:** busca no front e no bundle sem a chave administrativa.

#### 4. Ativar segurança em nível de linha, RLS (crítico)
- **Risco:** um usuário lê ou altera dados de outro.
- **Verificar:** RLS ligada em todas as tabelas expostas. Revise políticas de `select`, `insert`, `update` e `delete`, além de views, funções `security definer` e buckets.
- **Corrigir:** crie políticas por usuário ou organização. Evite `using (true)` em dados privados.
- **Comprovar:** com duas contas de teste, o usuário A não acessa dados do usuário B.

#### 5. Criptografar dados sensíveis (alto)
- **Risco:** um vazamento expõe dados pessoais (LGPD).
- **Verificar:** liste CPF, saúde, documentos, tokens de terceiros e similares. Veja como são armazenados e transmitidos.
- **Corrigir:** criptografia em repouso e em trânsito; criptografia por campo nos dados mais críticos; chave fora do banco. Não colete o que não for necessário.
- **Comprovar:** consulta no banco de teste mostra o campo protegido.

### Bloco B: Acesso e sessão

#### 6. Aplicar autenticação no servidor (crítico)
- **Risco:** esconder um botão não impede a chamada direta à API.
- **Verificar:** cada rota e função valida a sessão e a permissão. Confira se trocar um ID na requisição dá acesso a dados alheios.
- **Corrigir:** verificação centralizada (middleware) e checagem de dono do recurso em cada operação.
- **Comprovar:** sem login retorna 401; sem permissão retorna 403 ou 404.

#### 7. Travar o acesso aos registros de log (médio)
- **Risco:** logs costumam guardar senhas, tokens e dados pessoais.
- **Verificar:** quem acessa os logs e o que é gravado. Procure logs do corpo inteiro das requisições.
- **Corrigir:** acesso só para administradores, mascaramento de dados e prazo de retenção.
- **Comprovar:** amostra de log sem dados sensíveis.

#### 8. Bloquear a adulteração de campos (crítico)
- **Risco:** o usuário envia `role: admin` ou muda o preço na requisição.
- **Verificar:** endpoints que salvam o corpo recebido sem filtrar.
- **Corrigir:** lista de campos permitidos. `role`, preço, plano, `user_id` e status de pagamento são definidos no servidor.
- **Comprovar:** requisição com campo extra é rejeitada ou ignorada.

#### 9. Proteger os cookies de sessão (alto)
- **Risco:** roubo ou uso indevido da sessão.
- **Verificar:** atributos do cookie, expiração e se o logout encerra a sessão. Veja se há token em `localStorage`.
- **Corrigir:** `HttpOnly`, `Secure`, `SameSite=Lax` ou `Strict`, expiração e proteção contra CSRF quando necessário. Se o provedor usar outro modelo, registre o risco.
- **Comprovar:** cabeçalho `Set-Cookie` da resposta.

#### 10. Fazer o hash das senhas (crítico)
- **Risco:** um vazamento entrega as senhas dos usuários.
- **Verificar:** como a senha é salva. Texto puro, MD5 ou SHA simples é falha.
- **Corrigir:** Argon2id (preferencial) ou bcrypt com custo 10 ou mais. Com provedor de autenticação, não guarde senha em outro lugar.
- **Comprovar:** registro de teste no banco mostra apenas o hash.

#### 11. Limitar as tentativas de login (alto)
- **Risco:** adivinhação de senha por força bruta.
- **Verificar:** login, cadastro, código de verificação e recuperação de senha.
- **Corrigir:** rate limit por conta e por IP, espera progressiva e mensagem genérica que não revele se o e-mail existe.
- **Comprovar:** após várias tentativas em ambiente de teste, retorna 429.

#### 12. Adicionar proteções contra bots (médio)
- **Risco:** cadastros falsos, spam e consumo de créditos pagos.
- **Verificar:** formulários públicos e endpoints que geram custo (e-mail, SMS, IA).
- **Corrigir:** CAPTCHA ou Turnstile validado no servidor, rate limit e cota por usuário.
- **Comprovar:** requisição sem o token é recusada.

### Bloco C: Entradas e saídas

#### 13. Parametrizar as queries (crítico)
- **Risco:** SQL Injection.
- **Verificar:** SQL montada com concatenação ou interpolação, inclusive em funções do banco e consultas cruas do ORM.
- **Corrigir:** parâmetros. Errado: `"... where id = " + id`. Certo: `query("... where id = $1", [id])`.
- **Comprovar:** busca no código sem concatenação e teste com aspas na entrada.

#### 14. Validar todas as entradas (alto)
- **Risco:** dados inválidos quebram regras ou abrem falhas.
- **Verificar:** corpo, parâmetros, cabeçalhos usados e webhooks.
- **Corrigir:** esquema no servidor (Zod, Pydantic) com tipo, tamanho, formato e limites. Valide a assinatura dos webhooks.
- **Comprovar:** entrada inválida retorna 400 com mensagem clara.

#### 15. Escapar conteúdo do usuário na URL e na tela (alto)
- **Risco:** XSS e redirecionamento para sites falsos.
- **Verificar:** `dangerouslySetInnerHTML`, `innerHTML`, links e parâmetros como `?redirect=`.
- **Corrigir:** `encodeURIComponent`, lista de destinos permitidos e sanitização (ex.: DOMPurify). Não coloque dados sensíveis na URL.
- **Comprovar:** texto com marcação HTML aparece como texto, sem executar.

#### 16. Restringir o upload de arquivos (alto)
- **Risco:** arquivo malicioso, estouro de armazenamento ou exposição de documentos.
- **Verificar:** tipos aceitos, limite de tamanho, nome do arquivo e permissões do bucket.
- **Corrigir:** validar tipo real no servidor, limitar tamanho, gerar o nome no sistema e usar bucket privado com link temporário.
- **Comprovar:** arquivo proibido é recusado e outro usuário não acessa o arquivo.

#### 17. Enxugar as respostas de API (médio)
- **Risco:** a tela esconde, mas a resposta entrega dados demais.
- **Verificar:** `select *`, objetos de usuário completos, erros detalhados e listas sem paginação.
- **Corrigir:** devolver só os campos necessários, paginar e usar erros genéricos para o cliente.
- **Comprovar:** resposta sem hash, campos internos ou stack trace.

### Bloco D: Infraestrutura

#### 18. Adicionar headers de segurança (médio)
- **Risco:** facilita XSS, clickjacking e vazamento de endereços.
- **Verificar:** `curl -I` na URL publicada.
- **Corrigir:** `Content-Security-Policy` (teste antes em modo Report-Only), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` e `frame-ancestors`. Revise também o CORS.
- **Comprovar:** cabeçalhos presentes na resposta.

#### 19. Forçar o HTTPS (alto)
- **Risco:** interceptação de dados na rede.
- **Verificar:** acesso por `http://` em todos os domínios e subdomínios.
- **Corrigir:** redirecionamento permanente e HSTS.
- **Comprovar:** `curl -I http://dominio` mostra redirecionamento para HTTPS.

#### 20. Escanear dependências (alto)
- **Risco:** falhas conhecidas em bibliotecas.
- **Verificar:** `npm audit`, `pip-audit` ou equivalente.
- **Corrigir:** atualizar as críticas e altas, remover pacotes sem uso e rodar os testes. Evite `npm audit fix --force` sem revisar.
- **Comprovar:** nova varredura e testes aprovados.

## Itens complementares

Verifique e relate à parte, depois dos 20:
- **C1. Backup:** automático e com restauração testada.
- **C2. LGPD:** política de privacidade, base legal, consentimento quando couber e pedido de exclusão de dados.
- **C3. Monitoramento:** captura de erros, alerta de queda e de gasto anormal.
- **C4. Pagamentos:** webhook com assinatura validada, sem cobrança duplicada e sem guardar dados de cartão.
- **C5. Ambientes:** desenvolvimento separado da produção e modo debug desligado.
- **C6. Plano de reversão:** como voltar à versão anterior.

## Relatório final

Legenda: ✅ OK · 🔧 Corrigido agora · ❌ Falha pendente · ⚠️ Não verificado · ➖ Não se aplica

### 1. Resumo
Sistema, stack, data, ambiente testado e contagem por status.

### 2. Veredito
- **Não publicar:** há falha (❌) ou falta de verificação (⚠️) nos itens 1, 2, 3, 4, 6 ou 13, ou qualquer outra falha crítica.
- **Publicar com ressalvas:** sem bloqueios, mas com pendências.
- **Pronto para publicar:** os 20 itens OK, corrigidos ou não aplicáveis.

### 3. Tabela
| # | Item | Gravidade | Status | Evidência (arquivo, comando ou teste) | O que fazer |
|---|------|-----------|--------|---------------------------------------|-------------|

### 4. Plano de ação
Pendências em ordem de prioridade, com quem resolve e o esforço estimado.

### 5. Ações que dependem do usuário
Trocar chaves, configurar painel, DNS etc.

### 6. Explicação simples
Um parágrafo sem termos técnicos, para enviar ao cliente ou gestor.

## Regras

- Só marque ✅ com evidência. Sem acesso para conferir, marque ⚠️.
- Marque ➖ apenas com uma justificativa curta.
- Nunca escreva o valor de um segredo encontrado; informe só o arquivo e a linha.
- Adapte os comandos à stack do projeto.
- Use linguagem simples e objetiva.
- Este checklist não substitui um teste de invasão profissional.