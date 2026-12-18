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
- **Abas inferiores:** Home · Eat · Bars · Do · Map · More (Shopping, Wellness, Food & info).
- **Topo:** seletor Rio / Ilha Grande e legenda de preço sempre visível: $ <US$20, $$ 20–40, $$$ 40–70, $$$$ 70+, por pessoa.
- **Filtros:** Leaders' picks, tipo (subcategoria), faixa de preço e busca.
- **Listas:** linhas compactas que expandem ao tocar. Cada uma tem descrição, Google rating, reserva, horário, dica, botão "Open in Google Maps" e "Show on our map".
- **Mapa:** SVG desenhado à mão da Zona Sul.
  - Coordenadas lat/lng reais projetadas no desenho; pins numerados com os mesmos números das listas; ★ = hotel.
  - Pins próximos são afastados automaticamente, com uma linha até o ponto real.
  - Funciona arrastar, zoom e botões de bairro.
  - Não usa tiles porque o ambiente original (artifact do Claude) bloqueava imagens remotas.
  - **Na Vercel isso não é mais limitação**: dá para trocar por Leaflet + OpenStreetMap ou MapLibre, se quiser um mapa real.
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
  - Nicholas: Malta, Mee, Bar da Urca, Pedra Bonita.
  - Rodrigo: Pedra Bonita, Arpoador, Gurumê.
  - Dani: Gurumê, Sushi Leblon, Belmonte, Dois Irmãos, Bike Itaú, Joatinga, Zillê.
- Mee é $$$$ (cerca de US$150 por pessoa com bebidas).
- Nota dos bares termina com "Get a cold beer and enjoy!". A intro começa com "Oi, everyone!".
- Preços e ratings checados em 18/dez/2026; US$ com R$5,75.

## Pendências conhecidas
- **Fotos:** hoje a arte é SVG original. Fotos livres já selecionadas no Wikimedia Commons, que agora podem ser baixadas e usadas com crédito:
  - Botafogo/Corcovado visto do Pão de Açúcar (CC0, Wilfredor).
  - Ipanema/Leblon visto do Dois Irmãos (CC0, Wilfredor).
  - Pôr do sol no Arpoador (CC BY-SA 4.0, NMaia).
  - Escadaria Selarón (CC BY-SA 4.0, Donatas Dabravolskas).
  - Praia de Lopes Mendes (CC BY-SA 3.0).
  - Vila do Abraão (CC BY 2.0, Dave Lonsdale).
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
- Mapa é um esboço SVG próprio (`IGP` = lugares, `IGOUT` = contorno), não para navegação. Não usar a imagem do Instagram @ilhagrandeacontece (direitos dela).
- Nicholas's pick: Abraão → Lopes Mendes (T10 + T11).
