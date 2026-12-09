# Buscador do Embalo

Programa que busca empresas no Google Maps por nicho e lugar. É o motor da busca no mapa do Embalo: roda no computador do cliente, comandado pelo Claude, e manda o resultado pro painel.

## De onde vem

É uma cópia do [gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper) (licença MIT, © 2023 Georgios Komninos), na versão 1.30.1 (commit `1a83dee`). O `LICENSE` original está mantido, como a licença pede. O manual completo do original está em `README-original.md`.

## O que mudamos

- Nome do programa: `embalo-buscador`.
- Sem o aviso de patrocínio ao abrir.
- Não envia estatística de uso (só envia se alguém ligar `ENABLE_TELEMETRY=1`).
- Saíram imagens, páginas de patrocinadores e a habilidade de agente do original (a do Embalo fica no repositório do app).

## Como usar

Uma busca por linha num arquivo de texto:

```
imobiliária em Jurerê, Florianópolis
```

```
embalo-buscador -input buscas.txt -results resultado.json -json -lang pt -depth 6 -exit-on-inactivity 1m
```

Na primeira vez ele baixa um navegador próprio (uns 150 MB).

## Gerar os programas prontos

`make cross-compile` gera em `bin/` os programas pra Mac (Intel e Apple), Windows e Linux. O fluxo "Gerar programas prontos" do GitHub faz o mesmo.

## Uso responsável

Coletar dados do Google Maps automaticamente vai contra os termos de uso do Google. Volume alto de buscas pode gerar bloqueio. Pra abordar os contatos, vale a LGPD: se identificar, dizer onde achou o contato e tirar da lista quem pedir.

## Extensão pro app do Claude

A pasta `extensao/` tem a extensão "Embalo: busca no mapa": um servidor MCP local que o app do Claude (Mac e Windows) instala com dois cliques. Ela baixa o programa pronto desta página de versões, confere a integridade, roda a busca e envia o resultado pro painel do Embalo.

Pra gerar o arquivo: `npx @anthropic-ai/mcpb pack extensao embalo-busca-no-mapa.mcpb`.
