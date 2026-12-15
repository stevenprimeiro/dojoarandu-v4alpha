# Arandu v4alpha — prévia isolada

Esta publicação é uma demonstração estática do Arandu **v4.0.4**. Ela foi preparada para ficar separada do aplicativo publicado em `dojoarandu/`.

Os indicadores numéricos rolam ao abrir uma página, inclusive ao selecioná-la novamente. A rolagem dura aproximadamente 2 s; “reduzir movimento” mostra o valor diretamente. O selo no canto inferior indica quando essa preferência desativa a animação. Alterar filtros, abas ou dados não reinicia a animação.

## Limites da demonstração

- Os dados ficam apenas em memória e são apagados ao recarregar a página.
- O armazenamento do navegador é substituído nesta página por armazenamento temporário; a prévia não deve gravar no `localStorage` real.
- A Content Security Policy bloqueia conexões de rede (`connect-src 'none'`), workers e envios de formulário. Recursos que dependem de Supabase ou de outros serviços não funcionam.
- Não use esta prévia para dados reais nem como substituta da instalação oficial.

A publicação usa `index.html` e `assets/` na raiz para o GitHub Pages.
