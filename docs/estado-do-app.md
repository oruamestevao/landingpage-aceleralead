# Estado do site da Acelera Lead

Site institucional da Acelera Lead (sistema operacional para negócios locais), publicado no domínio `aceleralead.com`. É uma página estática: `index.html`, imagens em `assets/` e o arquivo `CNAME`. Este documento acompanha o repositório `oruamestevao/landingpage-aceleralead`, branch `main`.

> Este repositório é **público**. Não registre aqui dados de clientes, valores negociados, chaves ou qualquer informação interna.

## Reposicionamento para 2027 · 19/12/2026

Sobre a base 5fb341d, a página passa a destacar agentes no WhatsApp, CRM e criação de anúncios. Consultoria, tráfego e desenvolvimento são serviços separados. Os exemplos interativos são ilustrativos. A retomada automática está em implantação. Google Ads no painel e Perfil da Empresa são futuros. Em #planos, os três cartões aparecem lado a lado no computador e empilhados no celular. “Saiba mais” expande a comparação de recursos, com ✓ verde para itens incluídos e × vermelho para os demais. Os asteriscos remetem às condições no rodapé. Os cartões acompanham o tema claro ou escuro do site com destaques em azul. O Premium lista os benefícios com marcas verdes e informa o preço de R$ 69 mensais por número adicional, sem simulador. Os botões encaminham ao Responda, sem contratação automática. No Essencial, o cliente faz a própria configuração no app, sem taxa de implantação. O Essencial inclui CRM com um funil fixo e 3.000 respostas mensais. A edição de funis, a consulta de CEP, o criador de anúncios e as respostas ilimitadas no receptivo começam no Equipe. O Premium inclui cinco números, com adicionais pagos e unidades ilimitadas. Manter o texto visível, JSON-LD e llms.txt alinhados. A alteração comercial não modifica permissões ou cobranças do app. Antes da ativação, validar limites e acessos no app, o formulário e as prévias sociais.

A seção `#sob-medida` apresenta agentes e software de IA com preço a combinar, separados dos planos de assinatura. O botão encaminha ao Responda com `data-placement="ia-sob-medida"`. Validar a origem após publicação.

## Clientes e integrações

O carrossel aceita arraste horizontal com mouse ou toque. Ao arrastar uma coluna verticalmente, as vizinhas andam no sentido oposto. Soltar retoma a animação após uma pausa, respeitando o movimento reduzido. O Essencial usa azul claro e o Equipe usa o azul padrão nos cartões e no comparativo.

O carrossel inclui Brisanet e 9.7 Barbearia. Em `#plataformas`, as colunas alternam a direção vertical e viram uma grade estática com movimento reduzido. Todos os blocos são quadrados, inclusive os de AppBarber e Cash Barber. As 18 marcas anteriores aparecem junto a AppBarber, Cash Barber, HubSpot, Pipedrive, RD Station e Kommo. Integrações sob medida dependem das permissões oferecidas por cada ferramenta. Conferir a origem `integracoes` no Responda após publicação.

## Aparência

O site abre no modo claro. O botão de sol ou lua no cabeçalho alterna entre claro e escuro, inclusive no celular. O formulário externo Responda continua com a aparência própria. O navegador salva a escolha em `acelera-theme` no armazenamento local de cada domínio. Site e app mantêm preferências independentes. Após a publicação, conferir a troca e a persistência em dispositivos reais.

## Último marco

Revisão de 18/12/2026. Código integrado em [d243fe2](https://github.com/oruamestevao/landingpage-aceleralead/commit/d243fe22e60be651bcdc8066a15f33e6aff19e4a). Os PRs #14 a #16 integraram o sitemap, os dados estruturados, o redirecionamento do www e o IndexNow. O estado do projeto registra o 301 em produção. A [execução do IndexNow](https://github.com/oruamestevao/landingpage-aceleralead/actions/runs/49850359412) terminou com sucesso. Conferir a indexação do domínio canônico no Search Console e no Bing.

Em 16/12/2026, a revisão chegou a [14c0be3](https://github.com/oruamestevao/landingpage-aceleralead/commit/14c0be36042c200f12e14e24921bbb76b2594113). A página integrou os selos, a seção da parceria Hostinger e a cópia do cupom. Falta confirmar a versão publicada. Verificar no site o destino dos dois selos, o texto copiado e a atribuição da indicação na Hostinger.

Revisão de 28/11/2026. O commit de código examinado foi `1eb7c90561f87e32cf6912f9f482d620a71a4ee3`, de 18/11/2026 às 13h40 em Brasília: levou os diagnósticos para o formulário e passou a preservar a origem das campanhas. Não havia PRs abertos. [Commit examinado](https://github.com/oruamestevao/landingpage-aceleralead/commit/1eb7c90561f87e32cf6912f9f482d620a71a4ee3)

## O que já está integrado

- Reposicionamento do site para Consultoria de Marketing e Vendas + Tráfego, com destaque para o parcelado no preço da consultoria (15/11/2026). [PR #10](https://github.com/oruamestevao/landingpage-aceleralead/pull/10) · [PR #11](https://github.com/oruamestevao/landingpage-aceleralead/pull/11)
- Chamadas para o formulário público `responda.aceleralead.com`, que carrega o script de rastreamento das campanhas. O formulário e o rastreamento são mantidos no repositório do app (`app.aceleralead`, pasta `deployment/responda`).
- Entrada pelo painel em `app.aceleralead.com`.
- Histórico anterior: rebranding com hero em conversa de WhatsApp e teste grátis de 7 dias (PRs #8 e #9), fase de SaaS de autoatendimento (20/09) e seções de planos, clientes e plataformas (PRs #2 a #7).

## Integrações e produção

- O site responde pela CDN da Hostinger (cabeçalho `server: hcdn`). Em 16/12/2026 o HTML publicado era idêntico ao `index.html` da `main` (commit `14c0be3`), ou seja, a publicação acompanha a `main`. O arquivo `CNAME` é herança do GitHub Pages.
- A tag `canonical` aponta para `https://aceleralead.com/`. Desde 16/12/2026, `www.aceleralead.com` redireciona com 301 para o domínio sem `www` (confirmado no ar). O redirecionamento 301 de `www` para o domínio sem `www` fica no `.htaccess` do repositório. A API de redirecionamentos da Hostinger não aceita o `www` como origem, e um arquivo criado direto no servidor poderia travar a publicação via Git.

## Decisões atuais

- Página única e estática, sem build: o que está na `main` é o que vai ao ar.
- O formulário e o rastreamento de campanhas ficam no app, não neste repositório.

**Última evidência de produção localizada.** Nenhuma registrada no repositório.

**Pendência prioritária.** Confirmar no ar que o site publicado corresponde à versão aprovada e que os botões levam ao formulário com os parâmetros de campanha preservados (enviar um teste a partir de um link com UTMs e conferir a origem no CRM). Registrar aqui a data e o resultado.

## Parceria Hostinger

O selo oficial em SVG no rodapé leva a `#hostinger`. A seção explica domínio, hospedagem e VPS, identifica a indicação comercial e oferece cópia do cupom. O destino do link enviado e o cupom coincidem em `ORUESTEVAO20`, embora o texto visível do link enviado indique outro código. Mantivemos o destino original. Confirmar a atribuição da indicação e os planos elegíveis na Hostinger. Após a publicação, verificar a seção em `https://aceleralead.com/#hostinger`.

## SEO e busca por IA (GEO)

Implementado em 16/12/2026:

- `robots.txt` liberando todos os robôs, inclusive os de IA (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended), e apontando o sitemap.
- `sitemap.xml` com a página inicial. Atualizar o `lastmod` quando o conteúdo mudar.
- `llms.txt`: resumo factual do negócio, dos serviços e dos preços para assistentes de IA. **Manter em sincronia com os preços e serviços do `index.html`.**
- No `<head>`: `canonical`, meta `robots` com prévia de imagem grande e dados estruturados JSON-LD (`ProfessionalService`, `Person`, `Service` da consultoria, `SoftwareApplication` com a proposta de planos por unidade, `WebSite`, `WebPage` e `FAQPage`). **Ao mudar preço, plano ou FAQ na página, mudar também no JSON-LD.**
- Itens que estão nas seções ocultas (Mentoria ACL, números de resultado, "três passos") ficaram fora dos dados estruturados e do `llms.txt` de propósito.

- **IndexNow**: o arquivo `495a6ce666d2ab8312e47f98d28356c7.txt` na raiz é a chave do IndexNow. Ela é pública por definição do protocolo: o arquivo precisa ficar acessível para o Bing confirmar a posse do site. O workflow `.github/workflows/indexnow.yml` roda a cada push na `main` que mexe em conteúdo publicado: espera a Hostinger publicar e envia as URLs do `sitemap.xml` para `api.indexnow.org` (Bing, Yandex, Naver e outros). Também dá para rodar à mão em Actions → IndexNow → Run workflow. **Não apagar nem renomear o arquivo da chave.** Ao criar páginas novas, incluí-las no `sitemap.xml` para que sejam enviadas.

O domínio está verificado no Google Search Console por registro TXT no DNS. O sitemap foi enviado e a indexação da página inicial foi solicitada em 16/12/2026. O site foi importado no Bing Webmaster Tools na mesma data. Pendências fora do repositório: criar o Perfil da Empresa no Google e acrescentar o LinkedIn ao `sameAs` do JSON-LD quando o endereço for confirmado (os Instagrams `@aceleralead` e `@oruamestevao` já estão lá). Atendimento: Brasil todo, online.
