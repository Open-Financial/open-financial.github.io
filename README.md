# open-financial.github.io

Publica o [Open Financial](https://github.com/xandfcosta/open-financial) em
<https://open-financial.github.io>. O código do app, a licença (AGPL 3.0) e as issues ficam lá.

Este repositório existe para o app ter um endereço só dele. Nenhuma outra página pode ser
publicada nesta organização: ela conseguiria ler os dados que o app guarda no navegador.

## Como uma versão vai ao ar

Quando a CI passa na `main` do app, ela grava aqui, em `published`, o commit que deve ir ao ar, e
isso dispara a publicação. O histórico desse arquivo diz o que foi publicado e quando.

Também dá para publicar à mão:

```sh
gh workflow run publish.yml -R Open-Financial/open-financial.github.io
```

Vai ao ar a `main` do app, e só se a CI passou nela.
