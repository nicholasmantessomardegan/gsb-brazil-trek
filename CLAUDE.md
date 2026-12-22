# GSB NYE Brazil Trek – trip guide site

## O que é
Guia de viagem mobile-first para ~30 alunos da Stanford GSB.
- Viagem: Rio de Janeiro (4 dias) + Ilha Grande (3 dias), 26/dez/2026 a 2/jan/2027.
- Líderes: Daniela, Rodrigo e Nicholas.
- Hotéis:
  - Rio: Novotel Rio de Janeiro Leme, R. Gustavo Sampaio 320.
  - Ilha Grande: Pousada Recreio da Praia, R. da Praia 815, Vila do Abraão.
- Quase todo mundo vai abrir no celular, pelo link do grupo de WhatsApp.

## Objetivo agora
Publicar como site estático na **Vercel** com uma URL pública e limpa (ex.: `gsb-brazil-trek.vercel.app`), sem login, para quem não tem Claude.
- Repositório no GitHub já criado e vazio: `nicholasmantessomardegan/gsb-brazil-trek`. Foi criado como **public**; avaliar se vale tornar private, já que a Vercel Hobby faz deploy de repo privado.
- Passos:
  1. `git init`, commit dos arquivos desta pasta, push para `main`.
  2. Importar o repo na Vercel. Framework: "Other", sem build command, output dir = raiz.
  3. Conferir o deploy no celular.

## Arquivos
- `index.html` contém TUDO: HTML, CSS e JS num arquivo só, sem dependências nem build.
- A única coisa externa são as fontes Google Fonts (Poppins e Inter). Se não carregarem, o fallback é a fonte do sistema.
- `README.md`: descrição curta.

## Como o app funciona (index.html)
- **Abas inferiores:** Home · Eat · Bars · Do · Map · More. More abre um menu de 4 cards (Brazil tips, Food must-tries, Brazilian brands, Wellness & beauty), cada um com botão de voltar e igual nas duas cidades. Brands e Wellness são só do Rio.
- **Topo:** seletor Rio / Ilha Grande e legenda de preço sempre visível: $ <US$20, $$ 20–40, $$$ 40–70, $$$$ 70+, por pessoa.
- **Filtros:** Leaders' picks, tipo (subcategoria), faixa de preço e busca.
- **Listas:** linhas compactas que expandem ao tocar. Cada uma tem descrição, Google rating, reserva, horário, dica, botão "Open in Google Maps" e "Show on our map".
- **Mapa do Rio (desde 19/dez/2026):** mapa real com Leaflet 1.9.4 (arquivos locais em `vendor/leaflet/`) e tiles do OpenStreetMap, com atribuição obrigatória.
  - CARTO passou a exigir API key, por isso não é usado.
  - No modo escuro, os tiles recebem um filtro CSS de inversão.
  - Pins numerados são divIcons coloridos por categoria. Lojas com várias unidades têm um pin por unidade, todos com o mesmo número.
  - Tem botões +/−, ◎ (localização do celular; só funciona em https) e atalhos de bairro (`ZONES`: [lat,lng,zoom] ou [s,w,n,e] para enquadrar).
  - A numeração usa a caixa `BB` (até São Conrado). Ficam sem pin só os lugares sem `ll`: Joatinga, Uber Moto e Salões. O passeio de barco na Baía de Guanabara foi removido em 19/dez.
  - Para testar localmente: preview "site" em ../.claude/launch.json (servidor Node simples na porta 5173). Abrir o index.html direto do disco não carrega o Leaflet no painel.
- **Dados:** todos no array `P` dentro do `<script>`.
  - Campos: `c` (rio|ig), `k` (eat|drink|do|shop|well), `t` tipo, `n` nome, `a` área, `st` estilo (À la carte / All-you-can-eat (rodízio)), `h` hook, `d` descrição, `r`/`rv` rating/reviews, `p` [min,max] em R$, `est` (preço estimado), `pn` nota de preço, `rs` reserva, `hr` horário, `cost`/`dur`/`bk` (atividades), `tip`, `pk` (leader's pick), `ll` [lat,lng], `q` (query do Google Maps).
  - A faixa $–$$$$ é calculada pelo preço médio em US$, com `FX = 5.75`.
  - `FOOD` lista as comidas "must-try".
- **Restos do ambiente de artifact, seguros para remover:**
  - Listener `claude:export`.
  - CSS com `light-dark()` e `data-theme`; o dark mode segue o sistema.
  - `localStorage` (chave `trek2`), que guarda a cidade e as camadas do mapa e já está em try/catch.

## Regras de conteúdo (definidas pelos líderes)
- Usar apenas os lugares escolhidos pelos líderes. Não inventar lugares, preços ou horários; o que não foi confirmado fica sinalizado.
- Picks:
  - Nicholas: Malta, Mee, Pedra Bonita, Lagoa, Lopes Mendes (Bar da Urca saiu em 20/dez a pedido dele).
  - Rodrigo: Pedra Bonita, Arpoador, Gurumê.
  - Dani: Gurumê, Sushi Leblon, Belmonte, Dois Irmãos, Bike Itaú, Joatinga, Zillê.
- Mee é $$$$ (cerca de US$150 por pessoa com bebidas).
- Nota dos bares termina com "Get a cold beer and enjoy!". A intro começa com "Oi, everyone!".
- Preços e ratings checados em 18/dez/2026; US$ com R$5,75.

## Pendências conhecidas
- **Preços em Ilha Grande:** a maioria não foi confirmada online e está sinalizada no app.
- **Fornilha:** no Google Maps resolve para um pin chamado "Pizza house". Confirmar no local.
- **Maguje e Vista Bar:** sem preço publicado.
- **Melhorias opcionais:**
  - Meta tags Open Graph (título e imagem) para o link ficar bonito no WhatsApp.
  - Favicon.
  - Domínio próprio.

## Deploy (feito em 18/dez/2026)
- No ar em https://gsb-brazil-trek.vercel.app (Vercel, projeto `gsb-brazil-trek`, conectado ao GitHub).
- Todo push para `main` republica sozinho em ~1 min. Dá para editar pelo celular direto no github.com.

## Trilhas de Ilha Grande (aba Map, cidade Ilha Grande)
- Dados em `TRAILS` (T1–T16): distância e tempo SÓ DE IDA, do Guia Melhores Destinos (checado 18/dez/2026). Nível: fácil/médio/difícil; T13 (Papagaio) "perigosa" → Hard + guia.
- Mapa real (desde 22/dez/2026): Leaflet + OpenStreetMap, com o traçado das trilhas em `trails.js` (T1–T16 e `FALLS` = desvio para a cachoeira e a praia da Feiticeira), extraído do OpenStreetMap (ODbL, atribuição obrigatória no mapa). Código: `igmap()`, `igView()`, `tsheet()`; rótulos em `IGPT`, atalhos em `IGVIEW`. Campo `tr` num card de IG mostra o botão "Show on trail map". Distâncias e tempos do card continuam os oficiais; o T14 pela estrada mede ~9 km no OSM (oficial: 7 km). Não usar a imagem do Instagram @ilhagrandeacontece (direitos dela).
- Nicholas's pick: Abraão → Lopes Mendes (T10 + T11).

## Rodada de feedback dos amigos (19/dez/2026)
- **Numeração:** automática, na ordem em que aparece na tela (Eat → Bars → Do → Brands → Wellness, agrupado por tipo). Não fixar números à mão: o mapa usa os mesmos.
- **Vários endereços:** campo `loc:[{a,ad,ll,r,rv,q}]` = um card só, seção "Locations" com link do Maps por unidade, e o mesmo número em todos os pins.
- **Segundo tipo:** `t2` (o código aceita; hoje nenhum lugar usa. O filtro Rainy day e o Shopping Leblon saíram em 20/dez).
- **Aviso forte:** `warn` (usado no Uber Moto).
- **Fotos:** `img:'nome'` → `img/nome.jpg` (720px, Wikimedia Commons). O crédito fica em `PH` (autor, licença, página), mostrado no card aberto. 11 fotos foram enviadas pelos líderes em 19/dez e aparecem sem crédito (gavea, doisirmaos, mureta, joatinga, lagoa, bike, futevolei, heli, ubermoto, jardim, shopleblon). Em 19/dez também chegaram fotos para pedrabonita, lopes, feiticeira e papagaio. Lagoa virou Nicholas's pick; as trilhas de IG passaram a se chamar "Trail to Lopes Mendes Beach" e "Trail Aqueduto & Poção".
- **Estrelas do Google:** valores fixos (checados 18/dez) na linha fechada do card. Google ao vivo exigiria API key e cobrança.
- **Dados ainda faltando:** preços "not confirmed" (Maguje, Vista Bar, 111 Music Bar e 5 lugares de IG); Fornilha sem nota (no Maps aparece como "Pizza house"). Em 20/dez entraram as notas e os pins exatos de Gurumê Leblon, Jappa Copacabana, Tapí Leblon, Balada Mix Copacabana e das duas Smart Fit. O A&F do Rio Design Leblon fechou (Google: permanently closed), e o card passou para a unidade de Ipanema (R. Garcia d'Ávila 134).
- **Bodytech:** Copacabana 446 e 1144, confirmados no Google Maps em 19/dez. O Balada Mix Ipanema saiu porque não deu para confirmar.
- **Instagram:** campo `ig:'usuario'` (sem @). Mostra o logo do Instagram na linha do card fechado e um botão "Instagram" ao abrir. Também aceita um link completo (o Mee usa a página "popular", não um perfil). Todos os restaurantes do Rio têm. Bares: todos menos Baixo Gávea. Passeios do Rio: todos com reel.
- **Feedback 21/dez (seção 7 do doc):** Belmonte com 3 unidades (Ipanema, Leme, Leblon); Rua Dias Ferreira nos Botecos; Anselmi e Cia. Marítima (Shopping Leblon) nas Brazilian brands; Granado e Natura viraram cards separados. Os itens Shopping Leblon e Rainy day dessa seção NÃO foram feitos, porque o Nicholas pediu para tirá-los em 20/dez.
