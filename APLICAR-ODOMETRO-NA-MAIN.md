# Aplicar o odômetro numérico à `main`

Este documento contém o contexto verificado e um prompt pronto para colar na conversa do agente que trabalha no repositório original. O objetivo é portar **somente o efeito visual do odômetro**, integrá-lo corretamente à versão atual da `main`, validar no navegador e publicar no Pages original.

## Estado verificado em 15/12/2026

### Repositório original — destino

- Repositório: [`stevenprimeiro/dojoarandu`](https://github.com/stevenprimeiro/dojoarandu)
- Branch que alimenta o Pages principal: `main`, pasta `/`
- Pages principal: <https://stevenprimeiro.github.io/dojoarandu/>
- No momento da consulta, `main` estava no commit `f84f26cb5dccf20b2997e11e41ab400e492586fb` (`v3.3.94`). O `index.html` tinha `data-version="3.3.94"` e `APP.version: '3.3.94'`.
- Na cópia dessa versão examinada, não havia `const RC`, chamadas `RC.paraHTML()` nem chamada de `RC.animarTodos()` no `renderPage()`. **Confirme novamente antes de editar**, pois a branch principal pode avançar.

### Implementação de referência

- Repositório: `stevenprimeiro/dojoarandu`
- Branch histórica: `arena/v4alpha`
- Implementação inicial do odômetro: commit `14da935` (app `3.3.92`)
- Demonstração em GIF: commit `7bf6e9b`, arquivo `docs/preview/arandu-contador.gif`
- A implementação inicial usa CSS e JavaScript puros; não depende de React ou Framer Motion.

### Prévia isolada que foi testada

- Repositório: `stevenprimeiro/dojoarandu-v4alpha`
- Branch: `arena/7b307f37-dojoarandu-v4alpha`
- Página: <https://stevenprimeiro.github.io/dojoarandu-v4alpha/>
- Versão atual da prévia no momento deste documento: `4.0.5`, commit `8f84dd0`.
- A prévia passou a renderizar cada rolo com **30 células `<i>` reais** (0–9 repetido três vezes), em vez de depender de um pseudo-elemento com texto e quebra de linha. A posição ativa é aplicada como deslocamento em pixels pelo JS. A mola está desacelerada (`OMEGA = 5`), com duração observada de aproximadamente 1,9–2 s.
- A navegação explícita reinicia a contagem desde zero, inclusive ao selecionar novamente a página já ativa. Redesenhos internos com o mesmo valor não reiniciam a rolagem.
- A prévia mostra um indicador visual no canto inferior: “odômetro habilitado (~2 s)” ou “reduzir movimento: ativo (sem rolagem)”. Esse indicador foi útil para diagnosticar a diferença entre desktop e celular.
- **Importante:** a prévia tem isolamento próprio de demonstração (`localStorage`/`sessionStorage` em memória e CSP restritiva). Isso é específico da prévia e não deve ser copiado para o app real.

## Diagnóstico já confirmado

A preferência CSS `prefers-reduced-motion: reduce` desativa deliberadamente a animação. O usuário confirmou que a animação aparece no navegador do celular, mas não no computador; o indicador da prévia foi feito para distinguir essa configuração. É provável que o computador esteja pedindo movimento reduzido e o celular não.

No app principal, preserve a acessibilidade: se a preferência estiver ativa, mostre o valor final diretamente, sem rolagem. **Não remova a checagem nem force animação contra essa preferência.** Verifique no desktop e no celular o resultado de:

```js
matchMedia('(prefers-reduced-motion: reduce)').matches
```

`true` significa que a rolagem deve ficar desativada; `false` permite animar. O Windows e o macOS podem propagar essa preferência ao navegador.

## Prompt pronto para colar no agente da `main`

```text
Quero que você aplique o efeito visual de odômetro aos indicadores numéricos do app principal no repositório stevenprimeiro/dojoarandu, branch main, e publique pelo GitHub Pages principal após validar.

CONTEXTO VERIFICADO
- O Pages principal é https://stevenprimeiro.github.io/dojoarandu/ e a fonte estava configurada para main:/.
- Na última verificação (15/12/2026), main estava em f84f26cb5dccf20b2997e11e41ab400e492586fb, versão 3.3.94, sem o módulo RC, sem RC.paraHTML() e sem RC.animarTodos() em renderPage(). Reconfirme HEAD, versão, estado do Pages e conteúdo antes de editar.
- Referência da primeira implementação: branch arena/v4alpha, commit 14da935 (v3.3.92). GIF de referência: docs/preview/arandu-contador.gif no commit 7bf6e9b.
- A prévia testada em stevenprimeiro/dojoarandu-v4alpha está na versão 4.0.5, commit 8f84dd0. Use-a como referência técnica adicional, não como versão para copiar integralmente.
- No computador a preferência prefers-reduced-motion pode estar ativa mesmo se estiver desativada no celular. Esta preferência deve ser respeitada: não animar quando matchMedia('(prefers-reduced-motion: reduce)').matches for true.

ESCOPO E SEGURANÇA
1. Trabalhe no repositório original stevenprimeiro/dojoarandu e na branch main desta sessão. O usuário autoriza a atualização do app principal e de seu Pages para esta funcionalidade visual.
2. Faça um port seletivo do odômetro para a arquitetura atual da main. Não sobrescreva o index.html inteiro com o arquivo da prévia e não faça cherry-pick cego do projeto v4alpha: main evoluiu separadamente.
3. Não copie da prévia o shim de armazenamento em memória, a CSP `connect-src 'none'`, `worker-src 'none'`/`form-action 'none'`, a marca “PRÉVIA”, dados demo ou qualquer bloqueio do Supabase. Preserve o comportamento real de login, storage, sincronização, service worker/PWA e dados.
4. Não altere outras funcionalidades ou dados do app; o escopo é somente indicador, animação, acessibilidade e metadados/versionamento necessários.

COMPORTAMENTO OBRIGATÓRIO
- Cada dígito é um rolo vertical independente até o valor final, com movimento suave e visível (aprox. 1,8–2,0 s em abertura normal, ajustável se teste visual indicar).
- Ao abrir uma página ou ficha/diálogo, os dígitos partem do zero.
- Ao alterar o valor do mesmo indicador, rolar do estado anterior até o novo pelo caminho circular mais curto.
- Uma renderização interna com o mesmo valor não deve reiniciar a rolagem.
- Símbolos, `R$`, sinais, separadores decimais/de milhar, `%` e unidades permanecem parados.
- Datas, travessões e textos sem valor numérico não viram odômetros.
- A preferência `prefers-reduced-motion: reduce` precisa ser respeitada: nesse caso, mostrar imediatamente o valor final, sem animação.
- O número final deve continuar correto e legível por leitor de tela; manter um texto acessível único e ocultar as células decorativas da árvore acessível.

IMPLEMENTAÇÃO SUGERIDA / PONTOS A INSPECIONAR
- Compare `git show 14da935:index.html` com o index atual da main. Examine o CSS `.rc`, `.rc-d`, `.rc-jan`, `.rc-s`, o módulo `const RC = (() => { ... })()`, `RC.paraHTML(valor, chave)`, `kpiHTML()`, `renderPage()`, abertura de diálogos/fichas e todos os demais usos de indicadores.
- A implementação inicial está perto de `.rc` (~linha 994) e do módulo `RC` (~linha 8295) na versão histórica; não use esses números de linha como referência fixa.
- A versão testada mais robusta usa fita de 30 células DOM reais (`<i>0</i>`…`<i>9</i>` repetidas três vezes) por dígito. Isso evita depender de quebra de linha de um texto pseudo-elemento.
- O rolo fica na célula do meio (`BASE + dígito`) para permitir a volta 9→0 sem atingir a borda. O JS aplica o deslocamento ativo como pixels medidos por célula; não dependa exclusivamente de multiplicação CSS em `calc()` para animar.
- Preserve as chaves estáveis por indicador e a memória de posição/valor, para distinguir mudança de página, mudança de valor e redraw sem alteração.
- Navegação explícita deve reiniciar a página, inclusive ao clicar novamente no item já selecionado. Ações internas (filtros, abas, salvamento) não devem ser tratadas como nova abertura. Considere também voltar/avançar do navegador.
- A abertura de qualquer ficha/diálogo com números deve iniciar os contadores do próprio diálogo.
- Avalie desempenho: tabelas/listas podem conter muitos números; não crie dezenas de milhares de nós sem medir. Se necessário, instancie rolos apenas para indicadores visíveis e mantenha os valores acessíveis.

VERSÃO
- O usuário definiu a série 4.0.0 e pediu incremento de `0.0.1` por mudança concluída.
- Não copie `4.0.5` da prévia para main. Confira se main mudou. Para este único port, use a versão coerente com a política vigente: base 4.0.0 e patch 4.0.1 para a implementação, ou incremente `0.0.1` a partir da versão 4.0.x já existente se houver outra publicação entre o estado informado e sua execução.
- Atualize de modo consistente `APP.version`, `data-version`, título, versão exibida/exportações e mecanismos de cache/service worker que dependam da versão. Não deixe metadados divergentes.

TESTES E ACEITAÇÃO — NÃO ENCERRAR SÓ COM TESTE ESTÁTICO
1. Execute o app localmente em Chromium e, se disponível, ao menos outro motor (Safari/WebKit ou Firefox). Teste desktop e celular.
2. Com movimento permitido: abrir Hoje, Alunos, Financeiro e Relatórios; mudar de uma página para outra; voltar à mesma página e selecioná-la novamente; confirmar que os dígitos são visualmente perceptíveis e assentam no número correto.
3. Abrir uma ficha e um diálogo com indicadores: confirmar que cada rolo começa do zero.
4. Alterar um valor de indicador e confirmar o caminho mais curto. Redesenhar com o mesmo valor e confirmar que não recomeça.
5. Testar com `prefers-reduced-motion: reduce`: nenhum movimento, valor final imediato e correto. Registre separadamente a preferência efetiva no ambiente de teste.
6. Confirmar que moeda, sinais, separadores e porcentagem ficam fixos, e que datas/travessões/textos não viram contadores. Verificar o texto acessível com leitor de tela/DOM.
7. Inspecionar console/page errors, rede, Supabase, service worker e o cache de atualização sem desabilitar os serviços reais.
8. Gravar uma demonstração GIF/vídeo do site principal mostrando a rolagem em pelo menos duas páginas e uma ficha. Não use somente valores de transform calculados como prova: confira os pixels/renderização do odômetro.
9. Publicar na main/Pages principal, aguardar o workflow e confirmar URL, commit, versão visível e ausência de cache antigo (incluindo atualização do service worker). Não declarar publicado até o deploy ter sucesso.

Ao terminar, informe: causa encontrada, alteração feita, versão final, quais navegadores/preferências foram testados, duração observada, commit/deploy e o link do Pages principal. Se a preferência de reduzir movimento estava ativa no desktop de teste, diga isso explicitamente; não a contorne.
```

## Nota para quem aplica

O resultado esperado é o app principal continuar funcionando normalmente com dados reais. O efeito visual é local ao navegador e não deve alterar valores ou lógica de negócio. A diferença desktop/celular pode ser só a preferência de movimento; confirme o valor da media query em cada dispositivo antes de interpretar uma ausência de animação como regressão.