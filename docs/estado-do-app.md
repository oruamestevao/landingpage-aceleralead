# Estado do site da Acelera Lead

Site institucional da Acelera Lead (consultoria de marketing e vendas e tráfego pago com IA), publicado no domínio `aceleralead.com`. É uma página estática: `index.html`, imagens em `assets/` e o arquivo `CNAME`. Este documento acompanha o repositório `oruamestevao/landingpage-aceleralead`, branch `main`.

> Este repositório é **público**. Não registre aqui dados de clientes, valores negociados, chaves ou qualquer informação interna.

## Último marco

Em 16/12/2026, a revisão chegou a [14c0be3](https://github.com/oruamestevao/landingpage-aceleralead/commit/14c0be36042c200f12e14e24921bbb76b2594113). A página integrou os selos, a seção da parceria Hostinger e a cópia do cupom. Falta confirmar a versão publicada. Verificar no site o destino dos dois selos, o texto copiado e a atribuição da indicação na Hostinger.

Revisão de 28/11/2026. O commit de código examinado foi `1eb7c90561f87e32cf6912f9f482d620a71a4ee3`, de 18/11/2026 às 13h40 em Brasília: levou os diagnósticos para o formulário e passou a preservar a origem das campanhas. Não havia PRs abertos. [Commit examinado](https://github.com/oruamestevao/landingpage-aceleralead/commit/1eb7c90561f87e32cf6912f9f482d620a71a4ee3)

## O que já está integrado

- Reposicionamento do site para Consultoria de Marketing e Vendas + Tráfego, com destaque para o parcelado no preço da consultoria (15/11/2026). [PR #10](https://github.com/oruamestevao/landingpage-aceleralead/pull/10) · [PR #11](https://github.com/oruamestevao/landingpage-aceleralead/pull/11)
- Chamadas para o formulário público `responda.aceleralead.com`, que carrega o script de rastreamento das campanhas. O formulário e o rastreamento são mantidos no repositório do app (`app.aceleralead`, pasta `deployment/responda`).
- Link de cadastro para `app.aceleralead.com/signup`.
- Histórico anterior: rebranding com hero em conversa de WhatsApp e teste grátis de 7 dias (PRs #8 e #9), fase de SaaS de autoatendimento (20/09) e seções de planos, clientes e plataformas (PRs #2 a #7).

## Integrações e produção

- O arquivo `CNAME` aponta para `aceleralead.com`, o que indica publicação pelo GitHub Pages a partir da `main`. A configuração do Pages e a data da última publicação não puderam ser lidas pela API: a confirmar.

## Decisões atuais

- Página única e estática, sem build: o que está na `main` é o que vai ao ar.
- O formulário e o rastreamento de campanhas ficam no app, não neste repositório.

**Última evidência de produção localizada.** Nenhuma registrada no repositório.

**Pendência prioritária.** Confirmar no ar que o site publicado corresponde ao commit `1eb7c90` e que os botões levam ao formulário com os parâmetros de campanha preservados (enviar um teste a partir de um link com UTMs e conferir a origem no CRM). Registrar aqui a data e o resultado.

## Parceria Hostinger

Os selos oficiais em SVG no início e no rodapé levam a `#hostinger`. A seção explica domínio, hospedagem e VPS, identifica a indicação comercial e oferece cópia do cupom. O destino do link enviado e o cupom coincidem em `ORUESTEVAO20`, embora o texto visível do link enviado indique outro código. Mantivemos o destino original. Confirmar a atribuição da indicação e os planos elegíveis na Hostinger. Após a publicação, verificar a seção em `https://aceleralead.com/#hostinger`.
