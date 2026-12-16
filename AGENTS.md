# SharedAuth — guia de trabalho

<!-- comum: início. Cópia de _manutencao/compartilhados/AGENTS-comum.md; mude lá e rode sincronizar.py --aplicar. -->
## Regras comuns aos repositórios

**Escopo.** Confirme o checkout e leia a seção de validação deste projeto.
Em tarefas que cruzam repositórios, confira o guia de cada lado do contrato.
Use a documentação do assunto e o código que implementa a regra para resolver
divergências. Relatórios datados registram o estado observado naquela data.

**Autorização.** Deploy, publicação, alterações no VPS e exclusão de dados,
volumes ou backups exigem autorização do mantenedor. Respeite o escopo já
autorizado. Consultas de leitura pertinentes à tarefa e decisões técnicas
reversíveis estão incluídas. Não exponha dados privados nas consultas.

**Entrega.** Valide conforme a seção “Validação”. Em projetos com remoto,
use branch temporária e PR para a main. Aguarde a CI aplicável passar antes
do merge e remova a branch integrada. Dependabot segue por PR com revisão
e merge manual. Preserve o histórico da main, sem push forçado ou rebase.
Respeite pedidos de trabalho local. Informe comandos, resultados e pendências.
A exceção de desenvolvimento contínuo vale apenas para o site Villa Rica,
conforme o guia local. Deploy continua sujeito a autorização.

**Dados e dependências.** Identifique a origem dos dados e o alvo da operação.
Só trate como descartável o ambiente de teste identificado pelo projeto.
Guarde segredos fora do Git. Preserve o sigilo em documentos, código, imagens,
logs, diffs e relatórios.
Ao ampliar a faixa de uma dependência, preserve o piso verificado até haver
evidência de incompatibilidade.
Diante de alerta, confira a versão efetivamente resolvida no lock ou nas
constraints. Atualize e valide no ambiente do projeto. Registre motivo e data
de qualquer exceção.

**Testes.** Consulte `docs/TESTES.md` onde existir. Se um teste falhar, confronte
o resultado com o contrato e corrija o código, o teste ou o ambiente conforme a
causa. Execute em sequência as verificações que recriam o mesmo banco ou serviço.

**Manutenção dos guias.** Edite a fonte canônica dos arquivos compartilhados e
use o procedimento de conferência e aplicação em
`_manutencao/compartilhados/README.md`. No guia local, registre limites,
armadilhas, comandos e decisões próprias. Uma decisão com alternativas cabe
em ADR com a linha `Estado:`. Acima de 900 palavras locais, revise a concisão.
<!-- comum: fim -->

## O pacote

Biblioteca pública, estreita e versionada, com os contratos transversais que
os aplicativos já compartilham: sessão, CSRF, limite de login, senhas,
cabeçalhos e CSP, formatação, segredos por arquivo, UI comum e `/health`. Não
é um `commons` genérico. O nome fica, embora cubra mais que autenticação:
renomear mudaria imports em todos os consumidores sem ganho de contrato. A
tabela "Módulos públicos" do `README.md` é a lista de módulos e contratos.

Fica fora: transação, modelo, migração ou persistência (Django ou SQLAlchemy);
regra de domínio, papéis e permissões; modelo de usuário; segredos e strings de
conexão; decisão operacional de um consumidor só.

Para entrar algo novo, servem de guia: necessidade concreta em pelo menos dois
consumidores atuais, contrato coeso e testável isolado, núcleo neutro de
framework (integração em extra explícito) e nenhuma dependência de banco ou
domínio. São orientação, não portão: um caso fora deles pode entrar com o
motivo registrado. "Não uniformizar regras diferentes" recusa obrigar dois
consumidores a se comportarem igual, mas aceita parametrizar uma mecânica comum
para cada um declarar a sua regra (como `config.ler_flag(estrito=)` e a
política do consumidor em `ratelimit.iniciar_limiter`).

## Validação

```powershell
.\scripts\quality.ps1
```

Roda os três passos de `scripts/quality.passos` (build com `--pull`, `quality`
e `audit`), completos, antes de todo commit de código. O `.venv` local não é necessário.

- Só documentação: `git diff --check` e
  a conferência em Docker do guia de arquivos compartilhados.
- Antes de um consumidor adotar uma tag nova, valide o contrato afetado nele:
  em autenticação e segurança, build e testes, login no navegador, expiração de
  sessão e uma ação protegida por CSRF ou confirmação.

## Limites que o código não mostra sozinho

- **Layout `src/`.** O pacote só entra no `sys.path` instalado, então a suíte
  exercita o que os consumidores recebem, `package-data` inclusive. No layout
  plano anterior, um CSS fora do wheel passava despercebido.
- **Núcleo sem Flask.** O pacote-base tem `dependencies = []`, e `security`,
  `formatting`, `config`, `secrets`, `ui`, `logs`, `passwords` e `session`
  precisam importar sem Flask, Werkzeug, Flask-WTF ou Flask-Limiter; import de
  integração fica dentro da função ou no extra `[flask]`.
  `tests/test_nucleo_sem_flask.py` guarda isso num interpretador limpo.
- **Defaults fechados.** Exceção de segurança é explícita no ponto de consumo
  e coberta por teste; alteração pública tem caminho feliz e recusa.
- **Rate limit.** A biblioteca inicia o Flask-Limiter e dá a política de login,
  mas o backend é do consumidor: `memory://` conta por processo. Nos VPS, o
  Nginx limita o `POST /login` de verdade.

## Versão e release

Os consumidores fixam a dependência por tag Git ou pelo SHA do commit
(como no ConfortoTermico). Uma referência por tag usa
`sharedauth @ git+https://github.com/MSPA-Coder/SharedAuth.git@vX.Y.Z`, com
`[flask]` onde precisam da integração. Tag publicada é imutável. Toda mudança
pública ganha versão nova, pelo impacto. A tag nasce depois do push, sobre o
commit no `main`, e ganha na hora uma release com o que entra e o que muda na
adoção (`gh release create vX.Y.Z --verify-tag --notes-file notas.md`): a
página de releases é o changelog. A adoção não é simultânea; cada app mantém a
sua tag até passar nos próprios testes e no deploy.
