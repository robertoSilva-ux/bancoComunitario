# Banco Comunitário — evolução da arquitetura

**Pesquisa de segurança de APIs e de evolução tecnológica, com sequenciamento por gatilho**

| | |
|---|---|
| **Entrega** | *Evolução do projeto* — no material da disciplina, "Entrega 4 — Evolução do projeto" |
| **Autor** | Roberto Fabiano Cunha da Silva |
| **Disciplina** | Princípios e Padrões de Arquitetura — Projeto Integrador (IFRS Campus Rio Grande) |
| **Data** | 20/11/2026 |
| **Repositório** | <https://github.com/robertoSilva-ux/bancoComunitario> |
| **Continua** | [`visao-arquitetural.md`](visao-arquitetural.md), [`arquitetura/c4.md`](arquitetura/c4.md), [`adr/0001`–`0004`](adr/README.md) |
| **Estado** | **nada aqui está implementado** — este documento é pesquisa, proposta e critério de decisão |

> **Aviso de estado.** Este texto não descreve o sistema: descreve o que o sistema *poderia* ser. Nenhum
> dos mecanismos e tecnologias abaixo está no código. Cada escolha vem acompanhada do **problema com
> endereço no projeto**, do **lugar exato da arquitetura onde ela entraria**, do **custo que cobra** e do
> **gatilho** que a justificaria — inclusive nas que a conclusão recomenda **não** adotar agora. A seção 8
> entrega o roteiro da apresentação final e a 9 lista as fontes.

**Sumário**

1. [Ponto de partida](#1-ponto-de-partida)
2. [Método: como as escolhas foram feitas](#2-método-como-as-escolhas-foram-feitas)
3. [Segurança de APIs — três mecanismos](#3-segurança-de-apis--três-mecanismos)
4. [Evolução tecnológica — quatro tecnologias](#4-evolução-tecnológica--quatro-tecnologias)
5. [Arquitetura alvo](#5-arquitetura-alvo)
6. [Sequenciamento por gatilho](#6-sequenciamento-por-gatilho)
7. [Riscos da própria evolução](#7-riscos-da-própria-evolução)
8. [Apresentação final — roteiro da seção "Possíveis evoluções"](#8-apresentação-final--roteiro-da-seção-possíveis-evoluções)
9. [Referências](#9-referências)

---

## 1. Ponto de partida

Uma pesquisa de evolução só tem valor se disser com precisão de onde parte. A arquitetura do Banco
Comunitário tem, hoje, um núcleo de domínio sólido e uma **borda inteiramente desprotegida**: o dinheiro é
correto, a identidade não existe.

### 1.1 O que já está resolvido — e que a evolução não pode desfazer

| Problema | Como está resolvido hoje | Por que nenhuma tecnologia desta pesquisa substitui isso |
|---|---|---|
| Valor monetário exato | `Money` em centavos inteiros; `numeric` na coluna; string decimal no JSON | Criptografia, gateway e fila não tocam o caminho do valor — e nenhum deles corrige arredondamento |
| Entrada inválida | `src/http/validation.ts` antes de virar domínio, com mensagem por campo | WAF e validação de schema no gateway **complementam**; a regra de formato continua sendo do domínio |
| Erro tipado e contrato fechado | `src/models/errors.ts` + `instanceof` em `src/http/errorHandler.ts` (400/404/409/422; resto = 500) | 401/403/429 entram por **extensão** dessa taxonomia, não por exceção a ela |
| Atomicidade | `db.transaction` no adaptador: conta + lançamento; empreendimento + solicitação | É a razão pela qual distribuir o banco (§4.5) destruiria a garantia central do projeto |
| Fronteira entre módulos | `npm run check:hexagon` falha com exit 1 se o núcleo importar infraestrutura | Se uma evolução fizer a guarda falhar, ela está entrando no lugar errado |
| Fonte da verdade única | Um PostgreSQL, schema `public` (ADR-0003) | Cache, broker e réplica são **derivados** dela; nenhum vira fonte primária |

### 1.2 Lacunas, com evidência no código

Cada linha é um *driver* — não uma boa prática genérica. A coluna "onde dói" existe para que qualquer
mecanismo proposto depois possa ser rastreado até um problema real deste projeto.

| # | Lacuna | Evidência | Onde dói |
|---|---|---|---|
| **D1** | Nenhuma identidade | `src/app.ts` monta `express.json`, rotas, `/health`, 404 e handler de erro; **nenhum** middleware antes das rotas de negócio | Qualquer cliente que alcance a porta cria conta, deposita, saca e pede crédito |
| **D2** | Nenhuma autoria | `contract.prisma`: `Transaction` (`accountId`, `type`, `amount`, `description`, `createdAt`) e `CreditRequest` sem `createdBy` | Prestação de contas à comunidade não sabe *quem* lançou o quê (ASR 2) |
| **D3** | Conta sem dono | `Account` tem `holderName` e `document`, **não** tem `ownerId` | "O associado só movimenta a própria conta" (ADR-0004) não é verificável hoje |
| **D4** | Transporte em claro | `src/server.ts` chama `app.listen(3000)`, sem TLS; o C4 nível 2 já desenha "HTTPS/JSON" | Senha, token e CPF viajam legíveis — e a documentação diverge do código |
| **D5** | Nenhum limite de frequência | O único teto é `express.json({ limit: "100kb" })` (`app.ts:9`): teto de **corpo**, não de requisições | Flood consome pool de conexões, CPU (hash de senha) e o lock do saque |
| **D6** | Leitura sem paginação | `GET /accounts` devolve todas as contas (`account.routes.ts:19`) | Payload e memória crescem com a base; nenhum cache conserta isso |
| **D7** | Sem observabilidade | `console.error` em `app.ts:31` e `errorHandler.ts:30`; C4 §5 registra a ausência | O ASR de desempenho da entrega-1 ("dezenas de milissegundos") é **promessa não medida** |
| **D8** | Nada assíncrono | Sem fila, broker ou worker; notificação e serviços externos são `previsto` no C4 | Notificação, ciclo do crédito e prestação de contas periódica não têm onde acontecer |
| **D9** | Verificação manual | Scripts em `package.json`; sem CI, sem homologação (visão §3) | Cada entrega depende de alguém lembrar de rodar três comandos |

### 1.3 Restrições que filtram qualquer escolha

| Restrição | Efeito sobre a pesquisa |
|---|---|
| Um desenvolvedor, entrega semanal | O custo de uma tecnologia é medido em **processos novos que precisam de dono, backup e alerta** — não em licença |
| Stack fixada: Node.js + TypeScript + Express, PostgreSQL, Prisma | Evoluir é **adicionar contêiner de infraestrutura**, não trocar a stack |
| Sem CI, sem homologação, sem orçamento de nuvem | Nada que só exista como serviço gerenciado sem plano local equivalente |
| Dados fictícios hoje, dados de associados amanhã (LGPD) | Segurança é decisão de projeto; PII em log é proibida desde já, porque log é o que sobrevive ao incidente |
| Prisma 8 em RC | Recurso de tracing do ORM não pode ser pré-requisito de nenhuma proposta |
| Escopo declarado cresce (cartão popular, convênios, benefícios) | A arquitetura precisa aceitar módulo novo como adaptador, sem reescrever o núcleo |

---

## 2. Método: como as escolhas foram feitas

### 2.1 Cinco critérios, aplicados a todos os candidatos

1. **Driver concreto no projeto.** Não "boa prática de mercado": uma lacuna com id (D1…D9) e um cenário de
   falha reproduzível — quem faz o quê, contra qual endpoint, com qual consequência.
2. **Custo operacional compatível com um desenvolvedor.** Medido em processos, segredos, *jobs* de backup e
   telas de configuração. Uma tecnologia que exige operação dedicada custa mais que o problema que resolve.
3. **Reversibilidade.** Preferir o que se liga por configuração ou por um adaptador novo e se desliga sem
   tocar no núcleo. O que exige migração irreversível (HSTS *preload*, criptografia de coluna) espera.
4. **Aderência às fronteiras existentes.** A evolução entra na **borda** ou como **adaptador**; se exige mudar
   o domínio, o critério 1 precisa ser muito forte para pagar a conta.
5. **Verificabilidade.** Se não é possível escrever um teste ou script que **falhe** quando o mecanismo está
   quebrado, é intenção, não arquitetura. É o que `check:hexagon` já faz pelo isolamento do núcleo.

### 2.2 Rastreabilidade: de qual necessidade nasce cada escolha

| Driver | Escolha | Camada em que atua |
|---|---|---|
| **D4** | TLS/HTTPS + HSTS | transporte (borda) |
| **D1, D2, D3** | JWT de acesso curto + refresh rotativo + autorização no caso de uso | identidade e autorização |
| **D5** | Rate limiting em duas camadas | borda + aplicação |
| **D5, D2 (revogação), D6 (repetição de leitura)** | Redis como estado compartilhado | infraestrutura de estado |
| **D7** | Observabilidade (logs estruturados, métricas, OTLP) | transversal |
| **D8** | Mensageria com *transactional outbox* + worker | integração assíncrona |
| **D4 + D5 + D1** | Borda única (proxy reverso/API Gateway) | borda |
| **D6** | Paginação por cursor (não é tecnologia; é pré-requisito) | API |

Duas observações que valem para o resto do texto. Primeiro: **nenhuma escolha aqui substitui outra** — TLS não
autentica usuário, JWT não impede flood, rate limit não dá auditoria, observabilidade não protege nada.
Segundo: **as escolhas se encadeiam** — o rate limit por identidade só existe depois do JWT; a validação de
token no gateway força uma decisão de algoritmo no JWT; a revogação de sessão força um store compartilhado.
A ordem de implantação (§6) é consequência dessas dependências, não preferência estética.

### 2.3 A informação que falta para dimensionar

O documento escolhe tecnologia por **necessidade funcional e de risco**, não por **capacidade**. Isso é
deliberado — e é também a maior lacuna de entrada do projeto: não existe um único número de demanda. Sem ele,
toda decisão de infraestrutura da §4 é uma hipótese sobre ordem de grandeza.

| O que não existe hoje | Evidência | Consequência |
|---|---|---|
| Requisito de desempenho com número | a entrega-1 fala em "dezenas de milissegundos" sem cenário, carga ou percentil | não há meta contra a qual medir; "p95" é indefinido |
| Medição de uso | D7: só `console.error`, nenhuma métrica | não se sabe quantas requisições por dia chegam |
| Base de usuários | dados fictícios, sem contagem de associados | não se estima taxa de chegada nem pico |

**Estimar demanda não é dimensionar.** Pensar em quantidade de usuários e previsão de acessos — taxa de
chegada, picos e sazonalidade — é essencial para estimar demanda, mas o dimensionamento real de uma estrutura
de software depende ainda de latência (tempo de resposta), concorrência simultânea, peso do payload / custo
computacional por requisição (CPU, memória, I/O, banco de dados) e da própria arquitetura. São seis entradas
diferentes, e cada uma decide uma coisa:

| Entrada | O que ela determina | Como se obtém | O que muda no desenho |
|---|---|---|---|
| **Taxa de chegada (λ)** | throughput médio a sustentar | contas × operações/mês (estimativa *top-down*) ou medição em log | número de processos, pool, necessidade de cache |
| **Picos e sazonalidade** | fator de pico sobre a média (5×? 10×?) | calendário de uso: dia de feira, pagamento de benefício, fechamento contábil | dimensionar por p95/p99, nunca pela média; *burst* no rate limit |
| **Latência alvo** | orçamento de tempo por requisição | cenário de qualidade (aula 4) com percentil explícito | com p95 de 100 ms, sobra pouco para quatro saltos de rede |
| **Concorrência simultânea** | quantas requisições ao mesmo tempo | Lei de Little: `L = λ × W` | conexões do pool, workers, isolamento de transação |
| **Custo por requisição** | CPU, memória, I/O e número de queries | profiler, métrica por rota, teste de carga | teto de req/s por processo; `argon2id` no login é o caso extremo |
| **Peso do payload** | bytes por resposta, tempo de serialização, banda | medir a resposta real por rota e por tamanho de base | paginação (D6), limite de corpo, compressão |

Dois exemplos aritméticos, **ilustrativos**, mostram por que a ausência desses números impede decisão. Com
λ = 50 req/s e W = 40 ms, a Lei de Little dá L = 2 requisições simultâneas — um processo e um pool pequeno
bastam. Com W = 400 ms (uma consulta sem índice, por exemplo), L = 20: o pool de 10 vira fila e a latência
cresce sem que o throughput tenha mudado. No sentido oposto, se cada requisição custa 5 ms de CPU e o processo
dispõe de um núcleo, o teto teórico é ~200 req/s; trocando a rota por login com `argon2id` de 100 ms, o mesmo
núcleo atende ~10 logins por segundo — é por isso que o limite de login da §3.4 é 5/min por IP, e não 500.

**O que ainda se pode afirmar sem medir.** Um banco comunitário atende uma comunidade, não um país: a ordem de
grandeza é de centenas a poucos milhares de contas, e o pico não é *Black Friday* — é o dia do benefício, o dia
da feira e o fechamento da prestação de contas. Nessa ordem de grandeza, um processo Node e um PostgreSQL com
pool dimensionado atendem, o que sustenta a decisão de não distribuir o sistema (§4.5). Mas isso é **hipótese
rotulada**, não medição: se o número real for dez vezes maior, ou se o payload crescer com a base, o caminho
evolutivo muda de ordem (réplica de leitura, cache, extração de módulo) e as ondas da §6 deixam de bastar.

**Consequências diretas para o resto do documento.**

* Os limites de taxa da §3.4 são ilustrativos exatamente por isso: sem λ e sem custo por rota, o número é
  escolha, não cálculo.
* O gatilho do Redis (§4.4) — "segunda instância ou worker" — só se justifica quando a demanda medida mostrar
  que uma instância não basta.
* A crítica ao ASR de desempenho da entrega-1 (D7) não é só falta de observabilidade: é falta de **cenário com
  número**. Sem fonte, estímulo, ambiente e medida, "dezenas de milissegundos" não é requisito.
* O orçamento de infraestrutura da §6.3 fica incompleto sem custo por requisição: não se sabe quantas
  instâncias o custo operacional obriga a manter.

**O caminho barato, na ordem** (antes de fixar qualquer número de capacidade):

1. **Escrever dois ou três cenários de qualidade com número**, no formato da aula 4 (fonte, estímulo, artefato,
   ambiente, resposta, medida), com a premissa explícita de onde veio o número (contas × operações/mês).
2. **Instrumentar** (§4.3): sem métrica por rota não há λ nem W reais.
3. **Teste de carga sintético** (k6 ou autocannon) com base realista (10²–10³ contas), medindo p50/p95 por rota
   e o ponto em que o pool satura.
4. **Só então calibrar** rate limit, pool e timeout — e decidir sobre cache ou segunda instância. Cada passo é
   pré-requisito do seguinte.

| Se a demanda medida for… | O desenho que se sustenta | O que fica de fora |
|---|---|---|
| dezenas de req/s, p95 < 200 ms | um processo, um Postgres, borda com rate limit; Redis só para sessão | réplica, cache, broker dedicado |
| centenas de req/s ou p95 instável | pool maior, paginação, cache de leitura; worker separado | réplica de leitura ainda é prematura |
| milhares de req/s ou picos acima de 10× | réplica de leitura, cache, extração do módulo de maior custo | o monólito único deixa de ser a resposta |

---

## 3. Segurança de APIs — três mecanismos

Foram selecionados três mecanismos que cobrem **camadas diferentes** de proteção e que, juntos, formam uma
pilha: transporte → identidade → frequência. A seção 3.4 registra o que foi considerado e recusado, com o
motivo — porque a justificativa de uma escolha inclui o que ficou de fora.

### 3.1 O que está exposto hoje

| Endpoint | Dado que trafega | Autenticação | Risco principal |
|---|---|---|---|
| `POST /accounts` | nome, CPF/CNPJ, saldo inicial | nenhuma | Conta aberta em nome de terceiro; PII coletada sem base de titular |
| `GET /accounts` | **todas** as contas, com documento e saldo | nenhuma | Vazamento em massa de PII; sem paginação, é também um amplificador de carga |
| `POST /accounts/:id/deposits` | valor | nenhuma | Inflar saldo sem origem — problema contábil, não só de acesso |
| `POST /accounts/:id/withdrawals` | valor | nenhuma | Drenar conta alheia; o lock `forNoKeyUpdate` por conta transforma flood em contenção |
| `GET /accounts/:id/statement` | histórico completo | nenhuma | Leitura de histórico alheio (OWASP API1 — *broken object level authorization*) |
| `POST /credit/solidarity` | CNPJ, valor, finalidade | nenhuma | Solicitação de crédito em nome de terceiro (OWASP API6 — fluxo de negócio sensível) |
| `GET /`, `GET /health` | nada | pública, por decisão | Correto assim |

Nenhum desses endpoints é público **por decisão**: são públicos por ausência. A distinção importa porque rota
pública é escolha (com *allowlist* explícita) e API aberta é dívida — e a primeira precisa ser declarada no
código, não descoberta em auditoria.

### 3.2 Mecanismo 1 — TLS/HTTPS (confidencialidade e integridade em trânsito)

**Problema que resolve.** Hoje a API fala HTTP puro (`src/server.ts`). CPF, nome, valores e — depois do
mecanismo 2 — senha e token atravessam a rede legíveis. Três consequências concretas: (a) qualquer nó no
caminho lê o conteúdo — o Wi-Fi da associação, o proxy do provedor, o telecentro onde o associado acessa;
(b) qualquer nó no caminho **altera** o conteúdo sem que o cliente perceba (resposta de saque trocada por
erro, valor de depósito reescrito); (c) o cliente não tem como saber se está falando com o Banco Comunitário
ou com um servidor no meio. É a tática de **confidencialidade e integridade** da aula 4 aplicada ao canal, e
o único mecanismo desta lista que protege o que já existe sem tocar em uma linha de código de negócio.

**Onde seria aplicado.**

| Peça | Mudança |
|---|---|
| Proxy reverso na borda (Caddy, Traefik ou o *load balancer* do provedor) | Termina TLS 1.2+/1.3, redireciona `:80` → `:443` com 301, adiciona HSTS |
| API — `src/server.ts` | Passa a escutar em loopback/rede privada, atrás do proxy; `app.set("trust proxy", 1)` para que IP real e cookies `Secure` funcionem |
| Cabeçalhos HTTP (borda) | `Strict-Transport-Security: max-age=31536000; includeSubDomains` e `X-Content-Type-Options: nosniff` |
| Conexão com o banco (`DATABASE_URL`) | `sslmode=verify-full` com CA — hoje a conexão é local e sem TLS |
| Certificado | ACME (Let's Encrypt) ou CA interna, com renovação automática e alerta de expiração |

**Cuidados, limitações e trade-offs.**

* **Não autentica ninguém.** Com TLS e sem o mecanismo 2, qualquer cliente continua sacando de qualquer
  conta — só que por um canal cifrado. É proteção de canal, não de acesso.
* **A terminação cria um trecho claro interno.** Proxy → API precisa estar em loopback/rede privada (ou com
  TLS interno); sem isso, o problema só mudou de lugar. E a API precisa recusar tráfego que não venha da
  borda, senão o proxy vira decoração.
* **Certificado vencido = indisponibilidade total.** Segurança aqui *compra* risco de disponibilidade: por
  isso renovação automática e alerta são parte do mecanismo, não operação opcional.
* **HSTS é quase irreversível.** `preload` só depois de todos os subdomínios em HTTPS e de um período de
  observação; remover da lista de *preload* leva meses.
* **Não cobre dado em repouso** (dump, backup, volume) nem PII que escapa em log. Isso é outro mecanismo —
  e o mais barato deles é não logar documento, o que a §4.3 trata.
* **Custo de PKI interna** se o banco operar em rede sem internet: distribuir a CA nos clientes é trabalho
  real e recorrente. Com domínio público e ACME, o custo é um processo e um registro DNS.
* Efeito colateral positivo: com TLS e `trust proxy` corretos, o rate limit por IP passa a ver o IP real —
  os mecanismos 1 e 3 são acoplados na prática.

**O que não resolve.** Identidade, autorização, autoria do lançamento, abuso por usuário legítimo.

**Gatilho.** Imediato: no primeiro acesso vindo de fora de `localhost`. É a intervenção de maior retorno e
menor custo do documento inteiro.

### 3.3 Mecanismo 2 — JWT de acesso curto com refresh rotativo (autenticação e autorização)

**Problema que resolve.** A ausência de identidade (D1, D2, D3) produz quatro falhas distintas: qualquer
cliente movimenta qualquer conta; a listagem entrega o CPF de toda a comunidade; a solicitação de crédito pode
ser feita em nome de terceiro; e a prestação de contas não tem autoria. JWT resolve **quem é o portador** (e,
com `sub` + perfil, **o que ele pode**), desde que a autorização seja decidida onde a regra mora. É a tática
"autenticar/autorizar usuários" (aula 4) e a decisão já desenhada no ADR-0004 — esta pesquisa a detalha e
aponta o que o ADR ainda não resolve.

**Onde seria aplicado.** Um módulo de identidade autocontido, espelhando o padrão que já funciona:

| Peça | Caminho | Papel |
|---|---|---|
| Núcleo de identidade | `src/identity/{domain,application}` | `User`, política de senha, emissão/rotação de token, regras de perfil — sem Express, sem Prisma |
| Porta primária | `src/identity/application/ports/` | `Login`, `RefreshSession`, `Authenticate` |
| Porta secundária | idem | `UserRepository`, `RefreshTokenStore` |
| Adaptadores | `src/identity/adapters/{http,prisma}` | Rotas `/auth/login`, `/auth/refresh`, `/auth/logout`; persistência |
| Middleware | `src/app.ts`, **antes** das rotas de negócio | Popula `request.actor`; *allowlist* explícita de públicas (`/`, `/health`, `/auth/login`, `/auth/refresh`) |
| Autorização | caso de uso (núcleo) | "Associado só movimenta a própria conta" é regra de negócio, não de HTTP |
| Erros | `src/models/errors.ts` + `errorHandler.ts` | `UnauthenticatedError` (401), `ForbiddenError` (403), `RateLimitedError` (429) |
| Guarda | `scripts/check-hexagon.mjs` | Diretórios de `src/identity/domain` e `/application` entram na lista verificada |

A ordem de middlewares deixa de ser detalhe e passa a ser contrato:

```ts
// src/app.ts — proposta; a ordem é parte do desenho, não estilo
app.use(requestContext);          // requestId + log estruturado (§4.3)
app.use("/auth", authRouter);     // login/refresh: público, com rate limit próprio (§3.4)
app.use(authenticate);            // global; libera apenas a allowlist declarada
app.use(accountRouter);
app.use(operationRouter);
app.use(solidarityCreditRouter);
```

E a autorização, no núcleo, tipada pelo ator:

```ts
// núcleo — a regra não conhece Request, header nem status HTTP
withdraw(command, actor) {
  const account = await this.accounts.findById(command.accountId);   // NotFoundError
  if (actor.role === "associado" && account.ownerId !== actor.subject) {
    throw new ForbiddenError("Associado só movimenta a própria conta.");
  }
  const updated = account.withdraw(command.amount);                  // invariantes no domínio
  return this.accounts.save(updated, { actorId: actor.id });          // autoria do lançamento
}
```

**O que o ADR-0004 ainda não resolve — e esta pesquisa encontrou.** O ADR diz que o perfil vai no token e que a
autorização fica no caso de uso, mas **`Account` não tem dono** (`contract.prisma`: `id`, `holderName`,
`document`, `balance`). Sem vínculo conta↔pessoa, "o associado só movimenta a própria conta" é ou uma
comparação frágil por documento ou uma regra que não existe. As mudanças de schema que a autenticação
realmente exige:

| Modelo / campo | Por quê | Cuidado |
|---|---|---|
| `User` (`id`, `document` único, `role`, `passwordHash`, `createdAt`) | Identidade e perfil | `document` já é único em `Account` e em `SolidarityEnterprise` — decidir se a unicidade é por tabela ou por pessoa |
| `Account.ownerId` (nullable → backfill → `NOT NULL`) | Torna a autorização verificável | Migration aditiva em duas etapas (ADR-0003): primeiro nullable, depois *backfill*, depois constraint |
| `RefreshToken` (`id`, `userId`, `tokenHash`, `familyId`, `expiresAt`, `revokedAt`, `reusedAt`) | Rotação com detecção de reuso | Guardar **hash**, nunca o token; TTL e limpeza periódica |
| `Transaction.createdBy`, `CreditRequest.createdBy` | Trilha de auditoria (ASR 2) | Sem isso a autenticação não entrega o requisito que a motivou |

**Cuidados, limitações e trade-offs.**

* **Algoritmo e validação são superfície de erro.** `alg` fixo na verificação (nunca o `alg` do token),
  rejeição de `none`, `aud` e `iss` validados, tolerância pequena de relógio (`exp`/`nbf`) — o catálogo de
  falhas está na RFC 8725. Biblioteca: `jose` (JWKS, algoritmos modernos) em vez de uma implementação caseira.
* **HS256 × RS256/EdDSA é decisão acoplada à borda.** Segredo simétrico obriga *todo* validador a conhecer a
  chave de assinatura — inclusive o proxy. Se o gateway for validar token (§4.1), a migração para
  RS256/EdDSA com JWKS deixa de ser opcional.
* **Nada de PII no token.** JWT é legível por qualquer um que o tenha; `sub`, perfil e expiração bastam. CPF
  no payload vira dado pessoal em log de proxy, em histórico de navegador e em print de suporte.
* **Refresh em cookie `HttpOnly` + `SameSite=Strict` + `Secure` + `Path=/auth/refresh`**, com rotação e
  revogação da família em caso de reuso. Token de acesso em memória, nunca em `localStorage`.
* **Senha com `argon2id`** (parâmetros do OWASP, ≈19 MiB, t=2, p=1), custo no login e não no caminho quente —
  mas é exatamente esse custo que dá ao rate limit (§3.4) uma razão de existir.
* **Revogação é por expiração.** Com access token de 15 min, desligar um usuário comprometido leva até 15
  minutos — ou exige um store de sessão, isto é, estado compartilhado (§4.4). O ADR-0004 já reconhece que
  "parte do estado volta pela porta dos fundos"; a consequência prática é que JWT **não** elimina Redis, só o
  torna opcional no começo.
* **A assinatura dos casos de uso muda.** Todo caso de uso passa a receber o ator; todo teste de integração
  passa a precisar de token. É a maior entrega isolada do projeto e a que mais mexe em código existente.
* **Autorização de fachada é o risco real.** Middleware que autentica e controller que "confere" o perfil cria
  a aparência de controle sem a regra. A mitigação é teste **negativo por caso de uso** (sem token 401, token
  de outro perfil 403, token expirado 401, refresh reusado revoga) — e um `check:auth` que falhe se uma rota
  nova nascer fora da *allowlist*, no espírito do `check:hexagon`.

**O que não resolve.** Abuso por usuário legítimo (é rate limit), fraude do operador humano (é segregação de
funções e auditoria), dispositivo comprometido, e a integridade do valor — que já é do domínio.

**Gatilho.** No momento em que existir **um** usuário real ou **um** dado real de associado. Enquanto os dados
são fictícios, a ausência está declarada; a partir do primeiro CPF verdadeiro, a API aberta deixa de ser dívida
documentada e passa a ser incidente.

### 3.4 Mecanismo 3 — Rate limiting (limitação de exposição e de consumo)

**Problema que resolve.** Não existe limite de frequência (D5). Cinco cenários concretos, em ordem de
gravidade para *este* sistema:

1. **Força bruta e *credential stuffing* no login** (assim que o mecanismo 2 existir): sem limite, a lista de
   CPFs vazada de outro serviço vira tentativa em massa — e cada tentativa custa um `argon2id` de ~100 ms de
   CPU. O ataque derruba a API por CPU antes de acertar uma senha.
2. **Flood em escrita financeira.** `POST /accounts/:id/withdrawals` faz `forNoKeyUpdate` na linha da conta: cem requisições
   concorrentes na mesma conta serializam e seguram conexões do pool. O sistema fica *correto* e
   *indisponível* — o pior modo de falha para um banco.
3. **Abuso de fluxo de negócio** (OWASP API6): solicitação de crédito em volume, cada uma criando
   empreendimento e solicitação — custo de análise humana que a comunidade paga.
4. **Amplificação por leitura sem paginação** (D6): `GET /accounts` devolve tudo; dez chamadas por segundo
   serializam a tabela inteira e inflam a memória do processo.
5. **Enumeração de recursos.** Vale a nota honesta: os ids são UUID, o que torna a varredura por força bruta
   inviável — o vetor real é id vazado em log, print ou resposta de erro, e rate limit **não** resolve isso
   (resolve *limitar exposição*, tática da aula 4, não vazamento já ocorrido).

**Onde seria aplicado.** Em duas camadas, porque cada uma resolve um problema diferente:

| Camada | O que limita | Onde | Por que aqui |
|---|---|---|---|
| Borda (proxy) | requisições por IP, tamanho de corpo, tempo de resposta | configuração do proxy | Barra o flood **antes** de gastar CPU do Node; não exige deploy da aplicação para mudar o número |
| Aplicação | por identidade (`sub`), por rota e por recurso | `express-rate-limit` com store plugável, montado em `src/app.ts` e nos *composition roots* | Só o processo conhece o ator, a conta e o custo real da rota |

Limites iniciais **ilustrativos** — a calibragem vem de medição (§4.3), não de intuição:

| Rota | Limite de partida | Chave | Racional |
|---|---|---|---|
| `POST /auth/login` | 5/min e 20/h | IP **e** documento | Segura força bruta sem trancar o associado que errou a senha |
| `POST /accounts` | 5/h | IP | Abertura de conta é rara; volume é sinal |
| `POST /credit/solidarity` | 10/min, 60/dia | usuário | Fluxo com custo humano a jusante |
| `POST .../deposits`, `.../withdrawals` | 30/min, 5/s de *burst* | conta | Protege o lock e o pool, não a intenção |
| `GET .../statement` | 60/min | usuário | Leitura pesada e repetida |
| `GET /accounts` | 30/min | usuário | Com paginação (D6), o limite deixa de ser remédio |

Resposta correta é **429 com `Retry-After`** (RFC 6585 §4) e cabeçalhos de quota; erro genérico 500 para
excesso de requisição é um bug de contrato — o cliente precisa saber que pode tentar de novo.

**Cuidados, limitações e trade-offs.**

* **IP não é identidade — e neste domínio isso é grave.** O associado, o gerente e o conselho podem estar
  atrás do mesmo NAT do telecentro ou do Wi-Fi da associação: um limite por IP agressivo pune a comunidade
  inteira pelo abuso de um. Limite por IP é a camada **grosseira**, generosa; o limite fino é por identidade,
  o que torna o mecanismo 2 pré-requisito do mecanismo 3 na sua forma útil.
* **Store em memória não sobrevive ao processo.** Com duas instâncias, o limite efetivo é `N × limite`; com
  *restart*, o contador zera. Aceitável como primeiro passo (uma instância), inaceitável como estado final —
  daí o Redis em §4.4.
* **Não é proteção contra DDoS volumétrico.** Tráfego de vários Gbps se resolve no provedor/CDN, não no Node;
  confundir os dois leva a achar que a API está protegida quando não está.
* **Falso positivo custa disponibilidade.** Prestação de contas em lote, importação de associados e o próprio
  conselho puxando muitos extratos precisam de exceção **explícita e auditável** — não de "aumentar o limite
  geral", que anula o mecanismo.
* **Conflito direto com o ASR de disponibilidade.** Limite apertado degrada o serviço legítimo; limite frouxo
  não protege. É um trade-off entre atributos de qualidade, e o número tem de ser medido, não escolhido.
* **Rate limit ≠ regra antifraude.** Trinta saques por minuto podem ser legítimos para uma associação e
  fraudulentos para um asociado; *velocity check* por valor e por perfil é regra de domínio, não de HTTP.

**O que não resolve.** Usuário autenticado abusando **dentro** do limite; fraude de negócio; conta
comprometida com credencial válida.

**Gatilho.** Junto com o mecanismo 2 (o login é o alvo mais caro) e obrigatoriamente antes de expor a API à
internet.

### 3.5 Mecanismos considerados e não escolhidos

A recusa é parte da pesquisa. Cada linha tem um motivo **arquitetural**, não de gosto.

| Mecanismo | Por que não agora | Quando reconsiderar |
|---|---|---|
| **mTLS** | Resolve autenticação **serviço-a-serviço**; hoje há um processo e um banco. Exige PKI própria, distribuição e rotação de certificados de cliente, e um proxy que valide — custo alto para um cenário que não existe | Quando houver worker/parceiro consumindo a API; aí mTLS entre serviços vale mais que JWT entre eles |
| **API Keys** | Identifica **integração**, não pessoa: é estática, sem perfil, sem expiração e não permite atribuir operação a um associado | Na integração com o parceiro de convênios/pagamentos, combinada com mTLS e rotação |
| **OAuth 2.0 / OIDC** | Resolveria delegação e SSO, e permitiria usar `gov.br` como provedor (autenticidade forte do cidadão — atraente para banco comunitário). Custo: um provedor inteiro (Keycloak/Auth0), fluxos de autorização e uma pessoa para operar; e o token continuaria sendo JWT, apenas emitido por outro | Se o banco precisar de identidade verificada por terceiro, SSO entre sistemas ou acesso de parceiro em nome do associado |
| **Criptografia de campo (CPF/CNPJ)** | Conflito direto com o desenho atual: `document` é `@unique` e é a **chave de busca** do empreendimento (`findEnterpriseByDocument`). Criptografia não determinística quebra índice e busca; determinística (ou *blind index* HMAC) preserva igualdade mas vaza padrão de repetição — e falta decidir onde moram as chaves | Quando houver PII real e exigência de LGPD; antes disso, o barato é criptografia de volume + backup cifrado + proibição de PII em log |
| **WAF** | Depende de CDN/provedor gerenciado; as regras genéricas (SQLi/XSS) têm pouco alvo numa API JSON com Prisma parametrizado, e exigem *tuning* contínuo. Não substitui `src/http/validation.ts` | Depois de borda + logs: com tráfego observado, as regras passam a ter alvo e a ser avaliáveis |
| **Cofre de secrets (Vault/SSM/SOPS)** | Necessário no dia em que houver segredo de produção (chave JWT, credencial de banco). Hoje é `.env` fora do versionamento, com um processo e um desenvolvedor | Antes do primeiro deploy real — entra como pré-requisito (§4.6), não como mecanismo de API |
| **JWT sem refresh** | Access token longo para evitar refresh é o pior dos dois mundos: janela de revogação enorme e nenhum ganho de simplicidade | Nunca; se a complexidade do refresh não se pagar, a alternativa é sessão em cookie no servidor |

Duas recusas foram as mais difíceis e merecem registro: **OIDC/`gov.br`** e **criptografia de campo**. A
primeira é tecnicamente superior para identidade de cidadão, mas traz um sistema inteiro para um projeto de
uma pessoa sem usuários reais. A segunda é a resposta "correta" de LGPD e colide com a única chave de busca do
domínio de crédito — resolvê-la exige redesenhar índice e busca, o que é projeto, não tarefa.

### 3.6 Como os três se compõem

| Ordem | Mecanismo | Depende de | Habilita | O que continua faltando |
|---|---|---|---|---|
| 1º | TLS/HTTPS + HSTS | domínio + certificado | canal confidencial e íntegro; IP real para a borda | identidade, autoria, limite |
| 2º | JWT + refresh + autorização no núcleo | TLS (para não vazar token), `Account.ownerId`, taxonomia de erro | ator identificado, perfil, `createdBy`, auditoria | limite de frequência, revogação imediata |
| 3º | Rate limiting | JWT (para a chave por identidade) e `trust proxy` (para o IP real) | contenção de força bruta, flood e abuso de fluxo | fraude de negócio, DDoS volumétrico |

O encadeamento não é cronológico por acaso: cada mecanismo **muda o que o anterior consegue enxergar**. Antes
do TLS, o rate limit vê o IP do proxy; antes do JWT, não vê ator; sem os dois, um limite "por conta" é
inventável pelo cliente.

E uma distinção que fecha a seção: os três cobrem **confidencialidade, autenticidade e disponibilidade**. A
**integridade de negócio** — "saldo não pode ficar negativo", "saque não excede saldo", "valor é positivo e exato" — não é protegida por nenhum deles e já está resolvida no domínio (`Account`, `Transaction`, `Money`).
Segurança de API não substitui integridade de domínio, e vice-versa: é a razão pela qual a evolução deste
documento **não precisa** tocar em `src/models/`.

---

## 4. Evolução tecnológica — quatro tecnologias

As quatro foram escolhidas por resolverem problemas que a §1.2 já documenta, e ordenadas pelo valor que
entregam a **este** projeto — não pela popularidade de cada uma. Nenhuma exige trocar a stack; todas entram
como contêiner de infraestrutura ou como adaptador.

### 4.1 Borda única: API Gateway / proxy reverso

**Problema que resolve.** Hoje toda preocupação transversal de borda teria de viver dentro do processo Node:
TLS, limite, validação de token, cabeçalhos, CORS, *request id*, log de acesso. Isso significa (a) reiniciar a
API para mudar um número de limite, (b) repetir a mesma borda em cada processo novo, e (c) manter a API
diretamente exposta. A API é um único processo com um único ponto de falha **e** um único ponto de
configuração.

**Onde entra.** Na frente da API, como contêiner novo no nível 2 do C4: termina TLS, aplica rate limit por IP,
valida JWT por JWKS, impõe limite de corpo e de tempo, injeta `requestId`, emite log de acesso e — quando
existir um segundo processo — roteia por caminho.

**Módulos impactados.**

| Módulo | Mudança |
|---|---|
| `src/app.ts` | Auth passa a ter **duas camadas**: validação grossa no gateway, `request.actor` propagado; a API precisa aceitar apenas tráfego da borda (rede privada ou mTLS), senão o header de ator é forjável |
| `src/identity` | Expõe JWKS (chave pública) ou mantém a validação só na aplicação — decisão explícita, não acidente |
| `src/http/errorHandler.ts` | 401/403/429 passam a ter **duas origens** (gateway e aplicação): padronizar formato de erro e `requestId` nas duas |
| Deploy e testes | Integração continua subindo só a API (bom: teste não depende do gateway); um teste de contrato cobre a borda |

**Por que faz sentido para o Banco Comunitário.** É o lugar natural dos três mecanismos da §3 — e o único
ponto em que mudar um limite não exige novo release. Mais: é o pré-requisito do caminho evolutivo da aula 10
(*app dedicada* → serviço). Sem borda, extrair um módulo para processo separado significa expor **mais uma**
porta e repetir segurança em cada uma.

**Custos, limitações e trade-offs.**

* **Mais um processo, mais um SPOF.** Precisa de *healthcheck*, política de restart e alerta — ou a borda vira
  o motivo da indisponibilidade que ela deveria evitar.
* **Configuração como código, versionada.** Gateway configurado à mão é caixa-preta: ninguém sabe qual regra
  está aplicada. O arquivo de configuração entra no repositório e no diff como qualquer outro código.
* **Risco de duplicação de responsabilidade.** Validação de token no gateway é **grossa** (assinatura,
  expiração); autorização é **regra de negócio** e continua no núcleo. Confundir as duas produz autorização de
  fachada, com a agravante de parecer mais segura.
* **Gateway como *god object*.** Plugin com regra de negócio ("se valor > X, bloqueie") é lógica de domínio
  morando na infraestrutura — o oposto do ADR-0001.
* **Custo cognitivo real** de DSL, plugins e versionamento de configuração para um desenvolvedor só.

**"API Gateway" é categoria, não produto.** Para **um** serviço, um proxy reverso moderno entrega 80% por 20%
do custo:

| Opção | O que entrega | Custo | Quando escolher |
|---|---|---|---|
| Caddy / Traefik | TLS automático (ACME) e HSTS; Traefik traz rate limit e *forward-auth* nativos (no Caddy, o limite entra por módulo) | Baixo: um binário e um arquivo | **Agora** — cobre §3.2 e §3.4 na borda |
| Kong / API Management | Plugins, quota por consumidor, API keys, validação de schema, analytics, catálogo | Médio-alto: mais conceitos, mais configuração | Quando houver parceiro consumindo a API e catálogo a manter |
| LB do provedor (cloud) | TLS gerenciado, WAF, limite por IP | Baixo em operação, dependente do provedor | Se o deploy for em nuvem gerenciada |

**Gatilho.** TLS já (é o caminho mais barato para §3.2); gateway dedicado só quando houver **mais de um
processo** ou **parceiro externo** consumindo a API.

### 4.2 Mensageria com *transactional outbox*

**Problema que resolve.** Três necessidades do escopo declarado não pertencem ao ciclo da requisição: notificar
o associado (C4 nível 1, `previsto`), conduzir o ciclo do crédito (hoje `status` fica sempre `"pending"`) e
produzir a prestação de contas diária/semanal. Hoje, um `POST /credit/solidarity` grava e retorna; qualquer
envio de e-mail no caminho transformaria a indisponibilidade do SMTP em falha do banco, e um relatório pesado
competiria com saques pelas mesmas conexões. Há ainda um acoplamento que a guarda de imports **não** vê: ela
verifica `import`, não SQL — nada impede o módulo de crédito de ler a tabela `Account` (ADR-0003 admite isso).
Um evento é o que substitui leitura cruzada por contrato.

**Onde entra.** Como **porta secundária** do hexágono e um worker separado:

```ts
// adaptador Prisma do crédito — domínio e evento na MESMA transação
await db.transaction(async (tx) => {
  await repo.save(request, enterprise, tx);
  await outbox.record(tx, "credit.requested", { requestId: request.id, amount: request.amount });
});
// worker: SELECT ... FROM outbox WHERE published_at IS NULL
//         ORDER BY seq FOR UPDATE SKIP LOCKED LIMIT 50
```

O padrão é *transactional outbox*: a intenção de publicar é gravada com o dado, na mesma transação; o worker lê
a outbox e publica. Não há 2PC entre Postgres e broker, e nenhum evento é perdido se o processo cair entre o
commit e o envio.

**Módulos impactados.** `src/solidarity-credit/application/ports` (nova porta `DomainEventPublisher`);
`adapters/prisma` (grava a outbox na transação); `src/services/AccountService.ts` (evento
`transaction.recorded`); `contract.prisma` (modelo `Outbox` com `seq`, `type`, `payload`, `publishedAt`,
`attempts`); novo `src/worker/` (adaptador, **não** núcleo); C4 nível 2 (contêiner novo).

**Por que faz sentido para o Banco Comunitário.** O C4 já declara notificação como sistema externo previsto e a
prestação de contas é requisito do projeto — duas funções que, no ciclo da requisição, competem com o saque.
O outbox resolve isso sem transação distribuída e sem quebrar a atomicidade que o ADR-0003 protege. É também o
passo que a aula 10 chama de "fronteiras claras" antes de qualquer extração de serviço.

**Custos, limitações e trade-offs.**

* **Consistência eventual**: a notificação sai segundos depois, e um relatório pode ver o dia "quase fechado".
  Para prestação de contas isso é aceitável **se** o corte for explícito (fecha às 23:59, publica às 00:05).
* **Entrega pelo menos uma vez**: consumidor precisa ser idempotente (chave do evento), com DLQ e política de
  reprocessamento. Sem isso, um retry duplica notificação e — pior — duplica efeito financeiro se o consumidor
  escrever.
* **Mais um processo e um broker** para operar, monitorar e alertar. Sem observabilidade (§4.3), depurar uma
  fila é adivinhação — a ordem entre 4.2 e 4.3 não é arbitrária.
* **A outbox é acoplamento do domínio a um conceito de infraestrutura.** Mitigação: a porta declara "publicar
  este fato"; o adaptador escolhe outbox, fila direta ou log. O núcleo não conhece a palavra "outbox".
* **Custo na escrita quente**: uma linha a mais por transação. Barato, mas não zero — e é o tipo de custo que
  só aparece quando medido (§4.3).

**Escada de adoção** (adotar de baixo para cima, não tudo de uma vez; os números são as fases):

| Fase | O que é | Custo | Resolve | Não resolve |
|---|---|---|---|---|
| 0 | Nada (hoje) | — | — | notificação, relatório, ciclo do crédito |
| 1 | *Cron* + tabela de pendências (`notifiedAt IS NULL`) | Um `setInterval`/timer do sistema | Notificação fora do caminho da requisição | Múltiplos consumidores, ordem, garantia |
| 2 | Outbox + worker + broker (Redis Streams ou RabbitMQ) | Um processo + um broker | Garantia de publicação, fan-out, desacoplamento | Volume analítico, retenção longa |
| 3 | Kafka / barramento corporativo | Cluster, operação, schema registry | Throughput, retenção, replay em escala | O problema **deste** projeto |

**Gatilho.** Fase 1 quando a primeira notificação existir (é uma tarde de trabalho e não exige infra). Fase 2
quando houver um segundo consumidor ou quando o ciclo do crédito ganhar estados com efeitos externos.
Fase 3 nunca, com o volume de um banco comunitário — a menos que o escopo mude de ordem de grandeza.

### 4.3 Observabilidade: logs estruturados, métricas e OTLP

**Problema que resolve.** A única saída do sistema é `console.error` (D7). Isso significa: não há como responder
"quantos saques falharam por saldo insuficiente ontem", "qual o p95 do extrato", "por que esta requisição deu
500" sem reproduzir localmente; e a afirmação de desempenho da entrega-1 — "tempos de resposta na faixa de
dezenas de milissegundos" — é **promessa sem instrumento**. Um cenário de qualidade sem medida é uma intenção
(aula 4). Observabilidade é o que transforma ASR declarado em ASR medido, e é também a tática "detectar
ataques": 401 e 429 em massa por IP são sinal de ataque, e hoje não seriam vistos.

**Onde entra.** Transversal, na borda do processo — nunca no núcleo:

| Ponto | Mudança |
|---|---|
| `src/app.ts` | Middleware de `requestId` (aceita `X-Request-Id` da borda) + log de acesso estruturado |
| `src/http/errorHandler.ts` | Log JSON com `requestId`, rota, status e **classe** do erro — sem PII |
| `src/prisma/db.ts` | Instrumentação de query (duração, contagem) via OTel |
| `src/worker/` | Span por mensagem; `traceId` propagado do produtor ao consumidor |
| Métricas de negócio | `transactions_total{type,status}`, `credit_requests_total{status}`, `http_request_duration_seconds` |
| Coleta | OTel SDK → exportador OTLP → um backend único (local ou gerenciado) |

**Módulos impactados.** Só bordas (`app.ts`, `errorHandler.ts`, `db.ts`, worker). O núcleo **não** recebe
instrumentação — se `check:hexagon` começar a falhar por causa de telemetria, a instrumentação entrou no lugar
errado; o lugar certo é o *composition root* ou um decorator no adaptador.

**Por que faz sentido para o Banco Comunitário.** É a única das quatro que **muda como o projeto prova o que
afirma** — inclusive os ASRs que a disciplina avalia. Ela também é pré-requisito operacional de todas as
outras: sem métrica não se calibra rate limit, sem trace não se depura outbox, sem log de acesso não se detecta
abuso. E prestação de contas é, em parte, observabilidade de negócio: quantas operações, de que tipo, com que
valor — hoje isso só existe como consulta ad-hoc ao banco.

**Custos, limitações e trade-offs.**

* **O backend é o custo real.** Coletor + armazenamento + visualização é um stack inteiro (Grafana/Tempo/Loki,
  Jaeger, ou um serviço gerenciado por volume). Começar com log estruturado em arquivo + cinco métricas
  exportadas em `/metrics` custa quase nada e já responde à maior parte das perguntas operacionais.
* **Cardinalidade é armadilha.** `accountId`, `document` ou `requestId` como *label* de métrica explodem a série
  temporal e o custo. Identificador vai em **log e trace**, nunca em label de métrica.
* **PII em log é o novo vazamento.** `document` e `holderName` circulam em toda requisição; o logger precisa de
  *redaction* testada (um teste que falha se um CPF aparecer no log), não de disciplina humana.
* **Amostragem** é obrigatória em produção (100% em dev; fração em prod), e amostragem mal configurada esconde
  exatamente o caso raro que interessa — o erro que só acontece com uma conta.
* **Teatro de observabilidade**: dashboard que ninguém olha, alerta que ninguém atende. Métrica sem dono e sem
  limiar é custo, não observabilidade.

**Gatilho.** Imediato para o mínimo (log estruturado com `requestId` + redaction + três métricas): é requisito
do primeiro deploy real e pré-requisito do rate limit. Tracing completo quando houver worker — é aí que
atravessar processos passa a valer.

### 4.4 Redis como estado compartilhado

**Problema que resolve.** Três necessidades diferentes convergem para "estado fora do processo": (a) contador
de rate limit correto com mais de uma instância (§3.4); (b) revogação e rotação de refresh token com detecção
de reuso (§3.3), que o ADR-0004 admite exigir um store; (c) cache de leitura para consultas repetidas — a
listagem paginada e a consolidação de período já fechado para a prestação de contas. Hoje não existe nenhum
estado compartilhado: a API é um processo e o Postgres é o único estado.

**Onde entra.** Contêiner ao lado da API, com três papéis separados e TTLs distintos:

| Papel | Chave | TTL | Se perder, o que acontece |
|---|---|---|---|
| Contador de rate limit | `rl:{scope}:{chave}:{janela}` | segundos/minutos | Contadores zeram; limite fica temporariamente frouxo (aceitável) |
| Sessão/refresh | `rt:{familyId}` | dias | Todos precisam logar de novo (chato, não fatal) |
| Cache de leitura | `accounts:list:{cursor}` | 30–60 s | Uma consulta extra ao Postgres (aceitável) |

**Módulos impactados.** `src/app.ts` (store do limitador); `src/identity/adapters` (refresh store);
`controllers`/`services` (cache-aside, se adotado — **nunca** em saldo e extrato); C4 nível 2 e o `.env`.

**Por que faz sentido para o Banco Comunitário.** É a peça que faz os mecanismos de segurança da §3
funcionarem com **mais de um processo** — e o caminho natural quando o worker de §4.2 existir. Além disso,
picos de consulta em um serviço comunitário são previsíveis e repetitivos (mesma listagem, mesmo extrato),
o que é o caso de uso clássico de cache.

**Custos, limitações e trade-offs.**

* **Mais um componente com estado.** Backup, política de persistência, HA. Para contador de rate limit, perder
  tudo é aceitável (AOF/RDB desligados); para refresh token, não é — e essa diferença de requisito é um
  argumento para **não** usar a mesma instância para tudo sem pensar.
* **Cache de saldo corrompe o produto.** Prestação de contas não tolera leitura velha: saldo e extrato saem
  sempre do Postgres. Cache só em consulta derivada e idempotente (listagem, consolidação de período fechado).
* **Invalidação é a parte difícil**, e a tentação é "cachear tudo". A regra que evita o problema: cache só
  onde um valor obsoleto não muda decisão de negócio.
* **Não se paga com uma instância.** O gatilho honesto é "segunda instância **ou** worker" — antes disso,
  Redis é infraestrutura sem problema para resolver.
* **Alternativa sem Redis**: limitador no próprio Postgres (`INSERT ... ON CONFLICT DO UPDATE` por janela).
  Correto, sem componente novo, mas adiciona uma escrita por requisição no banco que já é o gargalo — e a
  borda (proxy) não sabe falar com Postgres.

**Veredito honesto:** entre as quatro, é a de **gatilho mais distante**. Se a apresentação tiver de cortar
uma, corte esta — e diga por quê. Antes dela, o problema de leitura se resolve com **paginação** (D6), que é
código, não infraestrutura.

### 4.5 Considerados e descartados

| Tecnologia | Por que não | O que a substitui aqui |
|---|---|---|
| **Microsserviços por módulo** (contas, crédito, notificação) | A aula 10 é explícita: extrair só com driver concreto (escala, *ownership*, deploy independente, isolamento de falha, tecnologia distinta) — nenhum existe. E há um custo específico deste projeto: a atomicidade conta + lançamento hoje é uma transação **local**; separar em serviços com bancos distintos exigiria saga/2PC e destruiria a garantia do ADR-0003 | Módulo autocontido (já feito no crédito) + borda + worker |
| **Kafka** | Cluster, *schema registry*, operação e retenção para um volume que cabe em uma tabela | Redis Streams ou RabbitMQ na fase 2 (§4.2) |
| **Kubernetes** | Orquestração para 2–4 contêineres; o custo de operar o cluster supera o de operar a aplicação | compose/systemd + proxy + restart policy |
| **Service mesh (Istio/Linkerd)** | Resolve mTLS, retry e telemetria **entre serviços**; não há serviços | mTLS pontual quando houver parceiro; OTel direto no processo |
| **Elasticsearch/stack de log própria** | Volume de log de um banco comunitário é ordens de grandeza menor que o custo do cluster | log JSON em arquivo + backend OTLP único |
| **GraphQL / BFF** | Nenhum cliente com necessidades divergentes; a API REST atende portal e app | REST + versionamento de contrato |
| **Feature flags** | Nenhum lançamento gradual com base de usuários a proteger | migration aditiva + *branch* por entrega |
| **CDN** | Não há conteúdo estático público | — |

### 4.6 Pré-requisitos transversais (não são "arquitetura", são condição de implantação)

Cinco itens que não entram na contagem das quatro tecnologias, mas sem os quais nenhuma delas sobrevive a um
deploy real:

* **CI mínimo** (GitHub Actions): `typecheck`, `test:unit`, `check:hexagon` em todo *push*; `test` com serviço
  Postgres e `prisma db migrate` em job separado. Hoje a verificação é manual (D9) — e um gate automático é o
  único jeito de a guarda de dependência continuar valendo quando o autor estiver com pressa.
* **Imagem da aplicação** e migrations como **job** separado — o ADR-0003 já diz que migration não roda
  sozinha em produção; a imagem não pode "consertar" isso.
* **Backup com *restore* testado.** O ADR-0003 registra que não há backup automatizado nem retenção. Para um
  banco, backup que nunca foi restaurado não é backup — é esperança.
* **Gestão de secrets** antes do primeiro segredo de produção (chave de assinatura, credencial de banco):
  `.env` + permissão restrita agora; SSM/SOPS/Vault quando houver mais de um ambiente.
* **Varredura de dependências** (`npm audit`, Dependabot): o projeto já depende de um ORM em RC; saber de CVE
  em dependência transitiva não é opcional.

---

## 5. Arquitetura alvo

O desenho abaixo é o **estado final das quatro tecnologias**, não a próxima entrega. Ele serve para responder
uma pergunta específica: *onde cada peça entra, e o que continua igual*.

### 5.1 Diagrama de contêineres — alvo

```mermaid
flowchart TB
    MORADOR(["Morador / empreendedor<br/>[Pessoa]"])
    GERENTE(["Gerente de conta<br/>[Pessoa]"])
    CONSELHO(["Conselho gestor<br/>[Pessoa]"])

    subgraph EDGE["Borda — nova"]
        PROXY["Proxy reverso / API Gateway<br/>[Contêiner: Caddy, Traefik ou Kong]<br/>TLS · HSTS · rate limit · JWT"]
    end

    subgraph BANK["Banco Comunitário — fronteira do sistema"]
        API["API REST<br/>[Contêiner: Node.js + Express 5]<br/>Casos de uso, domínio e autorização"]
        WRK["Worker de eventos<br/>[Contêiner: Node.js]<br/>Outbox e notificação"]
        DB[("PostgreSQL<br/>[Contêiner: dados]<br/>Contas, lançamentos, crédito, outbox")]
        REDIS[("Redis<br/>[Contêiner: estado]<br/>Limites, sessões, cache")]
    end

    subgraph OBS["Observabilidade — nova"]
        COL["Coletor OTLP<br/>[Contêiner: OpenTelemetry]<br/>Traces, métricas, logs"]
    end

    EMAIL["Serviço de e-mail<br/>[Sistema externo · previsto]"]

    MORADOR -->|"HTTPS/JSON"| PROXY
    GERENTE -->|"HTTPS/JSON"| PROXY
    CONSELHO -->|"HTTPS/JSON"| PROXY
    PROXY -->|"Encaminha autenticado"| API
    API -->|"SQL"| DB
    API -->|"Contadores e sessões"| REDIS
    API -->|"OTLP"| COL
    WRK -->|"Lê outbox — SQL"| DB
    WRK -->|"Publica evento"| REDIS
    WRK -->|"Envia aviso"| EMAIL

    classDef person fill:#1565c0,stroke:#0d47a1,color:#fff
    classDef new fill:#2e7d32,stroke:#1b5e20,color:#fff
    classDef keep fill:#1e88e5,stroke:#1565c0,color:#fff
    classDef data fill:#ffb74d,stroke:#ef6c00,color:#000
    classDef ext fill:#90a4ae,stroke:#607d8b,color:#fff
    class MORADOR,GERENTE,CONSELHO person
    class PROXY,COL,WRK new
    class API keep
    class DB,REDIS data
    class EMAIL ext
```

**Legenda:** verde = contêiner novo · azul = existente · âmbar = estado (PostgreSQL existente; Redis novo) ·
cinza = externo `previsto`. A fronteira do sistema continua a mesma; o que muda é a **borda** (que passa a
existir) e o **assíncrono** (que passa a ter onde acontecer).

> Versão vetorial para os slides e para o PDF desta entrega: `docs/img/evolucao-arquitetura-alvo.svg`,
> derivada deste bloco. Como em [`arquitetura/c4.md`](arquitetura/c4.md), o `.md` é a fonte: o PNG usado no
> PDF é gerado do SVG no momento da montagem e não é versionado. Mudou o diagrama, mudam os dois no mesmo
> commit.

### 5.2 O que muda em cada nível do C4

| Nível | Mudança | Por quê |
|---|---|---|
| **1 — Contexto** | Nenhum ator novo. Os dois sistemas externos (`e-mail`, `convênios`) deixam de ser `previsto` no dia em que o worker existir para o primeiro | O contexto só muda quando entra ator ou integração — e a arquitetura alvo não inventa nenhum |
| **2 — Contêineres** | Entram `Borda`, `Worker`, `Redis` e `Coletor OTLP`; a API deixa de ser o único executável | São as quatro tecnologias, cada uma como contêiner |
| **3 — Componentes** | Entra `src/identity` (hexágono próprio) e `src/worker`; `Outbox` e `createdBy` no contrato; guarda de dependência cobre os dois núcleos | Muda fronteira de módulo — é exatamente quando o nível 3 precisa mudar |
| **4 — Código** | Continua não produzido; `contract.d.ts` documenta a persistência | Mesma decisão da entrega anterior |

### 5.3 O que **não** muda

Esta é a parte que justifica o esforço das entregas anteriores:

* **O núcleo.** `Account`, `Transaction`, `CreditRequest`, `SolidarityEnterprise`, `Money` e `errors.ts` não
  recebem uma linha de infraestrutura. Autenticação entra no caso de uso como **parâmetro** (o ator), não como
  dependência de framework.
* **A transação local.** Conta + lançamento continuam atômicos no Postgres; o worker **lê** o resultado, não
  participa da escrita financeira. Nenhuma saga, nenhum 2PC.
* **A guarda de dependência.** Ela cresce (novos diretórios de núcleo), não afrouxa. Se `check:hexagon` passar a
  permitir `@prisma/*` no núcleo "porque agora tem identidade", a evolução falhou.
* **Um banco como fonte da verdade.** Redis e broker são derivados; podem ser apagados e reconstruídos sem
  perder dinheiro.
* **O contrato de erro.** 401/403/429 entram na mesma taxonomia tipada, com o mesmo `errorHandler`.

---

## 6. Sequenciamento por gatilho

A ordem não é por data, é por **dependência** e por **custo de adiar**. As ondas existem para que cada
incremento termine com a suíte verde — a mesma disciplina das entregas anteriores.

### 6.1 Três ondas

| Onda | Condição para começar | O que entra | Processos novos |
|---|---|---|---|
| **0 — borda mínima** | a API vai sair de `localhost` ou aparecer dado real | TLS + HSTS; identidade com JWT/refresh e `createdBy`; rate limit; log estruturado; paginação | +1 (proxy) |
| **1 — assíncrono e estado** | existe worker, notificação ou segunda instância | Redis, outbox + worker, métricas e tracing OTLP, CI com Postgres | +3 (worker, Redis, coletor) |
| **2 — parceiro e escala** | parceiro externo consome a API, ou o volume justifica | gateway dedicado, broker gerenciado, mTLS + API key, criptografia de PII, OIDC/`gov.br` | +1 a 2 |

### 6.2 Itens, esforço e critério de aceite

| Item | Onda · esforço | Critério de aceite (verificável) | Risco se adiar |
|---|---|---|---|
| **`EVO-01`** — TLS + HSTS na borda | 0 · P | `curl -I` devolve HSTS; `http://` devolve 301; API recusa conexão direta de fora | Token e CPF legíveis na rede |
| **`EVO-02`** — `Account.ownerId` + `createdBy` (migration aditiva) | 0 · M | Migration aplicada com `prisma db migrate`; `Transaction` gravada com ator; `migration status` limpo | Autorização inverificável |
| **`EVO-03`** — Módulo `src/identity` + JWT/refresh | 0 · G | 401 sem token; 403 com perfil errado; 401 expirado; refresh reusado revoga; `check:hexagon` cobre o novo núcleo | Dívida declarada vira incidente |
| **`EVO-04`** — Rate limit em duas camadas | 0 · M | Teste dispara 429 com `Retry-After`; `trust proxy` documentado; exceção de lote auditada | Força bruta e flood de escrita |
| **`EVO-05`** — Log estruturado + `requestId` | 0 · P | Teste falha se `document` aparece no log; toda resposta de erro traz `requestId` | Incidente sem investigação; PII em log |
| **`EVO-06`** — Paginação por cursor em `GET /accounts` | 0 · P | Resposta com `limit`/`cursor`; cursor inválido → 400; contrato antigo deprecado | Payload cresce sem limite |
| **`EVO-07`** — Outbox + worker + notificação | 1 · G | Falha do SMTP **não** falha o `POST`; evento após commit; consumidor idempotente | Notificação sem lugar |
| **`EVO-08`** — Redis (limites e sessões) | 1 · M | Dois processos respeitam o mesmo limite; sessão revogada em < 1 s | Limite efetivo = N × limite |
| **`EVO-09`** — Métricas + OTLP | 1 · M | `/metrics` com as três métricas; trace atravessa API e worker | Nenhum ASR medido |
| **`EVO-10`** — Borda dedicada + mTLS/API key | 2 · G | Parceiro autenticado por certificado + chave, com quota própria | Integração aberta |

### 6.3 Orçamento de infraestrutura

A conta que costuma faltar em proposta de evolução: **cada processo novo é um item de operação** (dono,
*healthcheck*, backup, alerta, atualização). Hoje: 1. Onda 0: 2. Onda 1: 5 (proxy, API, worker, Redis, coletor)
+ Postgres. Onda 2: 6–7. O critério 2 do método não é preciosismo: com um desenvolvedor, cinco processos já
significam que uma falha de madrugada não tem quem a atenda — e disponibilidade é ASR do projeto.

---

## 7. Riscos da própria evolução

| Risco | Como aparece | Mitigação |
|---|---|---|
| **Segurança de fachada** | Auth no middleware + checagem de perfil no controller; rate limit só em memória; TLS sem HSTS; token em `localStorage` | Teste **negativo** por caso de uso; `check:auth` falhando quando rota nasce fora da *allowlist*; revisão de que 403 é decidido no núcleo |
| **Duas fontes de decisão de acesso** | Gateway valida token e aplicação "confere de novo" com outra regra | Regra única no núcleo; gateway só valida assinatura e expiração |
| **Documentação divergindo do código** | O caso real: o C4 nível 2 desenha "HTTPS/JSON" e `server.ts` sobe HTTP puro | Regra de que diagrama e código mudam no **mesmo commit**; a lacuna D4 sai da §5 do C4 quando EVO-01 entrar |
| **Dimensionamento por intuição** | gateway, pool e limites escolhidos sem λ, W ou custo por requisição (§2.3) | cenários com número e teste de carga antes de fixar qualquer valor; os números de hoje estão declarados como ilustrativos |
| **Custo operacional crescente** | Quatro contêineres novos sem dono, sem alerta e sem backup | §6.3 como orçamento explícito; nada entra sem *healthcheck* e alerta |
| **PII em log e em trace** | `document` e `holderName` em toda requisição; `accountId` como label de métrica | Redaction testada; identificador só em log/trace; revisão de LGPD antes do primeiro dado real |
| **Dependência de fornecedor** | Gateway/broker gerenciado sem caminho de saída | Padrões abertos (OTLP, AMQP, S3), exportação de configuração e de dados |
| **Adiar indefinidamente** | "Depois da apresentação" — e o primeiro dado real chega antes | EVO-02/03 com critério de aceite no backlog, não como intenção; a ausência continua declarada no C4 até lá |

---

## 8. Apresentação final — roteiro da seção "Possíveis evoluções"

Seis slides, ~8 minutos, na ordem em que a banca costuma perguntar: *o que falta*, *o que você faria*, *por que
nessa ordem*, *o que você não faria*.

| # | Título | Conteúdo | O que dizer (1–2 frases) |
|---|---|---|---|
| 1 | **O que a arquitetura já garante** | Núcleo com domínio rico; `Money`; transação atômica; `check:hexagon` | "O dinheiro está correto e a fronteira é verificada por comando. O que falta não está no domínio: está na borda." |
| 2 | **As cinco lacunas que importam** | D1–D5 da §1.2, com a evidência (`app.ts` sem middleware, `Account` sem dono, HTTP puro) | "Nenhum endpoint é público por decisão — são públicos por ausência. E o C4 já desenha HTTPS que o código não faz." |
| 3 | **Três mecanismos de segurança, em camadas** | TLS → JWT/refresh → rate limit; tabela "o que cada um **não** cobre" | "Cada um resolve uma camada diferente. TLS não autentica ninguém, JWT não impede flood, e nenhum dos três dá integridade de saldo — isso o domínio já faz." |
| 4 | **Quatro tecnologias, um diagrama** | Diagrama da §5.1 com verde = novo | "A borda hospeda a segurança; o worker hospeda o assíncrono; o coletor transforma ASR declarado em ASR medido; o Redis é o estado que falta quando houver mais de um processo." |
| 5 | **O que eu não faria — e por quê** | Microsserviços (perde a transação local), Kafka, K8s, criptografia de campo (colide com índice único de `document`) | "Recusar também é decisão de arquitetura: microsserviço aqui trocaria uma transação local por uma saga, e o projeto inteiro existe para não ter saga." |
| 6 | **Sequência por gatilho** | Ondas 0/1/2 e a conta de processos (1 → 2 → 5) | "Não é roadmap por data: é por condição. Onda 0 sai com uma pessoa; onda 1 só quando houver worker; onda 2 quando houver parceiro." |

Duas perguntas prováveis, com resposta pronta:

* *"Por que não OAuth2/OIDC de cara?"* — Porque o token continuaria sendo JWT; o que se ganha é emissão
  padronizada e delegação, ao custo de um provedor inteiro para um projeto sem usuários reais. A alternativa
  fica registrada para quando houver exigência de identidade verificada (`gov.br`).
* *"Por que não microsserviços, já que o módulo de crédito é hexagonal?"* — Porque o driver não existe (aula 10)
  e o custo é concreto: conta + lançamento hoje são atômicos em uma transação local; separar serviços trocaria
  isso por saga e consistência eventual — o oposto do ASR de integridade que sustenta o projeto.
* *"Quantos usuários o sistema vai ter?"* — Não há número, e o documento diz isso: existe uma hipótese
  de ordem de grandeza (centenas a poucos milhares de contas) e um plano de medição (§2.3). O que muda com o
  número é o caminho, não o núcleo: até dezenas de req/s, um processo e um banco bastam; acima disso, réplica,
  cache e extração de módulo entram na ordem.

---

## 9. Referências

**Material da disciplina**

* `Projeto_Integrador.pdf` — escopo do Banco Comunitário e calendário de entregas.
* Aula 4 — *Attribute-Driven Design e normas/modelos de qualidade*: cenários de atributo de qualidade,
  ISO/IEC 25010 (confidencialidade, integridade, autenticidade) e táticas de segurança (resistir, detectar,
  recuperar). Aula 7 — *arquitetura hexagonal*; aula de *Clean/Onion*: portas, adaptadores e direção das
  dependências.
* Aula 10 — *Monólito, monólito modular e microservices*: granularidade, caminho evolutivo e o critério de
  extrair um serviço "apenas quando houver driver concreto". Aula de documentação arquitetural — C4 e ADR.
* `Case_study__banking_system.pdf` — ADD 3.0 em sistema bancário *brownfield* (evolução, não *greenfield*).

**Normas, especificações e guias**

* ISO/IEC 25010 — qualidade de produto; segurança como característica com subcaracterísticas.
* OWASP **API Security Top 10** (2023) — API1 (BOLA), API2 (autenticação quebrada), API4 (consumo ilimitado
  de recursos) e API6 (acesso irrestrito a fluxos de negócio sensíveis); **ASVS** e **Automated Threats to
  Web Applications** (*credential stuffing*).
* RFC 7519 (JWT), RFC 8725 (JWT — *best current practice*), RFC 6749 (OAuth 2.0), RFC 8446 (TLS 1.3), RFC 8996
  (depreciação de TLS 1.0/1.1), RFC 6585 §4 (429); NIST SP 800-52 Rev. 2 (TLS) e SP 800-63B (autenticação).
* Lei 13.709/2018 (LGPD) e, se o banco operar como instituição regulada, a política de segurança cibernética
  exigida pelo Bacen (Resolução 4.658/2018).
* Bass, Clements & Kazman — *Software Architecture in Practice* (táticas); Cervantes & Kazman — *Designing
  Software Architectures: A Practical Approach* (ADD 3.0).

**Padrões e ferramentas citados**

* *Transactional outbox* (Chris Richardson, microservices.io) e `SELECT … FOR UPDATE SKIP LOCKED` (PostgreSQL).
* OpenTelemetry (especificação, SDK para JavaScript, convenções semânticas HTTP); Caddy e Traefik (TLS automático,
  HSTS; *forward-auth* e rate limit nativos no Traefik); `express-rate-limit`, `jose` (JWT/JWKS), `argon2`.
* Redis — contador com TTL e *sliding window*; Redis Streams como broker leve.
