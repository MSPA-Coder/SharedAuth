# SharedAuth

Biblioteca Python interna e versionada com contratos transversais já usados
por mais de um aplicativo do mantenedor. O pacote reúne segurança,
formatação e componentes de interface que precisam permanecer iguais entre
consumidores; não é SSO, framework de aplicação nem um `commons` genérico.

O nome `SharedAuth` permanece mesmo com o escopo atual além de autenticação.
Renomeá-lo agora mudaria imports e dependências dos consumidores sem melhorar
os contratos oferecidos.

## Ambiente oficial

| Atividade | Ambiente |
| --- | --- |
| Lint, testes e auditoria da biblioteca | Docker Compose |
| `.venv` local | Não é necessária |

## Escopo e critérios de entrada

Os critérios abaixo orientam o que pertence a este pacote. São um filtro para
ele não virar depósito, não um portão: um caso que fuja deles pode entrar, com o
motivo registrado na mudança.

- há necessidade real em pelo menos dois consumidores atuais;
- o contrato é coeso e pode ser testado de forma isolada;
- o núcleo permanece neutro de framework, ou a integração usa um extra
  explícito;
- não há dependência de banco de dados nem de regras de domínio.

Em geral, conveniência futura, uma única chamada duplicada ou a tentativa de
uniformizar regras legitimamente diferentes entre aplicativos não bastam para
uma adição.

Permanecem nos consumidores:

- atomicidade, transações, modelos, migrations e persistência em Django ou
  SQLAlchemy;
- regras de domínio e autorização por papéis ou permissões;
- modelo de usuário e telas administrativas associadas;
- `SECRET_KEY`, outros segredos e strings de conexão;
- identidade visual específica e decisões operacionais de infraestrutura.

## Instalação e fronteira de dependências

A versão atual é `0.16.0`. Os consumidores instalam diretamente da tag Git
(ou do commit dela),
sem acompanhar branch ou usar instalação editável.

Aplicativo que usa somente o núcleo:

```text
sharedauth @ git+https://github.com/MSPA-Coder/SharedAuth.git@v0.16.0
```

Aplicativo Flask:

```text
sharedauth[flask] @ git+https://github.com/MSPA-Coder/SharedAuth.git@v0.16.0
```

O pacote-base não declara dependências. Estes módulos podem ser importados
sem carregar Flask, Werkzeug, Flask-WTF ou Flask-Limiter:

- `sharedauth.security` — constantes e montagem de cabeçalhos/CSP; a função de
  registro recebe um app ou blueprint pronto por tipagem estrutural;
- `sharedauth.formatting` — números, inteiros, moedas e percentuais em pt-BR;
- `sharedauth.ui` — caminhos dos assets, severidades e geração de SVG; os
  imports necessários à integração Flask ficam dentro das funções de registro;
- `sharedauth.passwords` — a **política**: piso de tamanho, alfabeto da senha
  temporária e as regras da troca. O Werkzeug entra só dentro de `gerar_hash`
  e `conferir_hash`, na primeira chamada, pelo mesmo motivo de `ui`. Um
  consumidor Django usa `gerar_senha_temporaria` sem instalar Flask; se
  chamar as funções de hash sem o extra, recebe `ImportError` ali.

O extra `[flask]` instala Flask, Flask-WTF, Flask-Limiter e Werkzeug para os
demais módulos e para as funções Flask de `security` e `ui`.

## Módulos públicos

| Módulo | Contrato |
|---|---|
| `sharedauth.security` | Cabeçalhos defensivos, CSP fechada por padrão, `montar_csp` e registro em Flask/Blueprint. `registrar_cabecalhos(no_store_html=True)` (opt-in) põe `Cache-Control: no-store` nas respostas HTML sem sobrescrever o que a rota decidiu. |
| `sharedauth.formatting` | `numero`, `inteiro`, `moeda`, `moeda_com_sinal` e `percentual`, com opções explícitas de ausência e zero. |
| `sharedauth.config` | `ler_flag` (booleano de ambiente, estrito por padrão) e `montar_url_postgres` (URL de conexão com escape correto). Python puro. |
| `sharedauth.secrets` | `ler_arquivo_de_segredo` e `resolver_segredo`: `NOME_FILE` antes de `NOME`, recusa ausente, vazio, valor de exemplo (`valores_recusados`) e curto demais (`comprimento_minimo`), trava opcional do caminho esperado. Nenhuma mensagem carrega o valor. Python puro. |
| `sharedauth.logs` | `sanitizar_log`: redige credencial reconhecível (`CHAVES_SENSIVEIS`, inclusive `cookie`, `session`, `sessionid` e `csrf`) e neutraliza injeção de linha antes de um texto de fora ir para o log. Descarta o que passa de `TETO_DE_ENTRADA` antes de inspecionar, para o custo não acompanhar o tamanho de uma mensagem escolhida de fora. Rede, não garantia — a defesa primária é não pôr segredo em mensagem. Python puro. |
| `sharedauth.ui` | Assets CSS/JS, caminho para estáticos no Django, blueprint estático no Flask, severidades, ícones SVG e global Jinja. `registrar_ui(app, max_age_segundos=...)` e `url_do_asset` trocam os 304 por cache local, com a versão do pacote na URL. |
| `sharedauth.estaticos` | `instalar_versao_de_estaticos`: todo `url_for` de estático, do app e dos blueprints, ganha o hash do conteúdo, e quem pede a versão certa recebe um ano de cache. Pedido sem versão ou com versão antiga revalida. É o caminho preferível em app Flask, por cobrir todos os arquivos sem mudar os templates. |
| `sharedauth.passwords` | Piso de senha, validação, hash e conferência por Werkzeug; `conferir_login(hash_, senha, *, ativo=True)` para o login com tempo igual em todos os caminhos (ver abaixo); senha temporária para reset pelo administrador e validação da troca feita pelo próprio dono. |
| `sharedauth.session` | Configuração dos cookies de sessão e de “lembrar-me” no Flask, incluindo a duração de cada um; e a amarra entre a sessão e a senha em vigor (`marca_de_sessao`, `marcas_conferem`, `identificador_de_sessao`, `separar_identificador`), que faz a troca de senha derrubar as sessões abertas em outros lugares. Esta segunda metade é Python puro. |
| `sharedauth.csrf` | Inicialização isolada de `CSRFProtect` por app Flask. |
| `sharedauth.ratelimit` | Inicialização isolada de `Limiter` por app, política padrão de login de 10 tentativas por minuto, política opcional do consumidor e `aplicar_limite`/`isentar_limite` por endpoint. |
| `sharedauth.access` | Proteção padrão-nega para rotas Flask, com redirect HTML, resposta de API e `HX-Redirect`; `requer_papel` para a verificação binária de papel na view; `requer_troca_de_senha`, que prende na tela de troca quem está com senha temporária; e `url_proximo_seguro`, o outro lado do `?next=` que a própria proteção gera. |
| `sharedauth.messages` | Blueprint com templates de flash normal/OOB para HTMX e CSS das quatro severidades. |
| `sharedauth.health` | Registro de `GET /health`, sonda opcional e isenção explícita do limiter. |

`sharedauth.ui` entrega `CAMINHO_ESTATICO` para `STATICFILES_DIRS` do Django e
`registrar_ui(app)` para Flask. Sem argumento, o blueprint serve com ETag/304,
como sempre serviu: o corpo não trafega, mas cada página confirma os dois
arquivos com o servidor. Para trocar isso por cache local, ligue o prazo e a
URL versionada **juntos** — `registrar_ui(app, max_age_segundos=UM_ANO_EM_SEGUNDOS)`
no bootstrap e `{{ sharedauth_asset('sharedauth-ui.css') }}` no template. Prazo
longo sem versão na URL prende o navegador no arquivo antigo depois que o
consumidor atualiza a tag. Já `messages`, `health`, `access`, `session`,
`csrf` e `ratelimit` exigem o extra `[flask]`; `passwords` exige apenas para
as duas funções de hash.

### Envio único (v0.14.0)

`sharedauth-ui.js` impede que uma escrita saia duas vezes e mostra que ela está
em andamento. Vale para o POST comum e para o HTMX (qualquer verbo que não
seja GET, inclusive `htmx.ajax` com `source: form`): o formulário recebe
`aria-busy="true"` e os botões de envio ficam desabilitados com
`data-sa-travado` (o CSS mostra o indicador). Um novo envio do mesmo
formulário é descartado. A liberação vem de evento: `htmx:afterRequest` (com
sucesso ou erro), a troca de página no POST comum, ou `pageshow` na volta pelo
cache do navegador.

- Formulário que **não troca de página** (download) declara
  `data-sa-envio-livre`.
- Quem envia por um caminho próprio usa `window.sharedauth.travarEnvio(form)`
  e `liberarEnvio(form)`.

Isso reduz o envio duplo; **a garantia é do servidor**, e o padrão da frota é:

- **há chave natural** (o mesmo provento não existe duas vezes): restrição
  única no banco e o `IntegrityError` tratado como "já cadastrado" -- nunca
  erro 500;
- **não há chave natural** (dois lançamentos iguais podem ser legítimos):
  token de uso único gerado na renderização do formulário e gravado numa
  tabela com restrição única, na mesma transação da criação.

## Rate limit e topologia

`sharedauth.ratelimit` fornece a inicialização e a política de login; ele não
escolhe a arquitetura de armazenamento nem a proteção de borda. O armazenamento
em memória é local ao processo e não coordena contadores entre workers,
contêineres ou servidores. Portanto, `memory://` não deve ser tratado como
proteção completa de produção.

No VPS atual, o Nginx compartilhado também limita `POST /login`. Uma topologia
diferente precisa manter proteção equivalente na borda ou configurar storage
compartilhado para o Flask-Limiter. Essa decisão e sua operação pertencem a
cada consumidor.

O limite efetivo da biblioteca sozinha é o da política (10 tentativas por
minuto, por IP) vezes o número de workers do consumidor, e não há limite por
conta: o modelo de usuário é do consumidor, e bloquear conta num sistema de um
só dono viraria negação de serviço contra ele.

## Login com tempo igual

`passwords.conferir_login(hash_, senha, *, ativo=True) -> bool` sempre gasta o
scrypt: contra o hash do usuário, ou contra um hash descartável quando ele não
existe. Sem isso, o curto-circuito `usuario is None or not usuario.ativo or
not conferir_hash(...)` responde rápido para login inexistente ou inativo e
entrega, pelo tempo, quais logins existem. Chame-a antes de decidir pelo
usuário:

```python
usuario = buscar_usuario(login)  # pode ser None
ok = conferir_login(
    usuario.senha_hash if usuario else None, senha,
    ativo=bool(usuario and usuario.ativo),
)
if not ok:
    return erro_generico()  # mesma mensagem para qualquer falha
```

## Versionamento

Tags publicadas são imutáveis e nunca são reescritas. Toda mudança de contrato
público ou de comportamento compartilhado exige nova versão/tag e validação em
cada consumidor que adotar a atualização. Mudança incompatível de assinatura
ou semântica requer incremento de versão compatível com esse impacto; os
aplicativos podem atualizar em momentos diferentes porque suas dependências
continuam fixadas na tag ou no commit adotado. O que cada versão traz está nas
[releases](https://github.com/MSPA-Coder/SharedAuth/releases).

Além da suíte desta biblioteca, a adoção deve validar no consumidor ao menos o
build, os testes, o login real, a expiração da sessão e uma ação protegida por
CSRF/confirmação, conforme o contrato alterado.

## Validação local sem instalar ferramentas no host

O Compose constrói o ambiente Python 3.15 travado em `uv.lock`. Execute lint,
testes e auditoria sem instalar ferramentas no Windows:

```powershell
.\scripts\quality.ps1
```

O script roda os passos listados em `scripts/quality.passos` (build, lint e
testes, auditoria). Rode-o completo antes de cada commit: é essa verificação
que vale, e o commit vai direto ao `main`, sem PR. A CI roda depois de cada push e repete o build
sem cache semanalmente, só como aviso; ela reprova dependências com CVEs
conhecidas ou achados HIGH/CRITICAL do Trivy. O Dependabot chega por PR; o
merge é manual.
