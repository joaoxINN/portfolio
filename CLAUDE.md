# Portfólio do João Benedito

Site de uma página só (`index.html`), sem framework e sem build. HTML, CSS e JavaScript no mesmo arquivo.

## Como falar com o João
- Sempre em português do Brasil, direto e curto.
- Ele está começando em programação e em Git: explique cada comando antes de rodar.
- Um passo de cada vez. Espere a aprovação dele antes do próximo.

## Conceito
"Madrugada": o João de costas, de moletom branco com capuz e headset preto, programando em três monitores. É quem trabalha de dia no atendimento e programa à noite. Só os objetos são em pontos; o fundo do site inteiro é preto com o azul só no centro (`--degrade`). O site é só escuro: o João mandou tirar o tema claro.
- A cena precisa ser leve: as peças paradas são juntadas (`juntar`), as sombras são calculadas uma vez e a qualidade cai sozinha em computador fraco ou sem aceleração de vídeo (`NIVEIS`).
- Monitores: esquerda mostra o projeto escolhido no menu, meio tem a foto que o João mandou (`FOTO_MONITOR`), direita tem os cards de fotos sempre passando (com o mouse em cima o boneco olha, clicar abre).
- Fotos: `<article id="p-fotos">` abre duas fileiras de cards. A lista é `FOTOS` (arquivos na pasta `fotos/`) e `FOTOS_MINI` é a miniatura que aparece no monitor. `fotos/foto-XX.webp` é a grande e `fotos/cards/` tem a pequena, todas sem metadados. Os originais do João ficam na mesma pasta e não podem ir para o ar (guardam o local); o `.gitignore` já bloqueia.
- Na mesa há três carrinhos de F1 de montar; na parede, um quadro com um carro de F1 de bico para baixo. As costas do moletom têm a estampa `ESTAMPA`.
- A cena da abertura é 3D (Three.js, carregado da internet) e fica na função `madrugada()`. Sem internet ou sem 3D, aparecem as mãos em pontos no lugar.
- No meio da página há três partes: `<atendimento>`, `<sobre mim>` e `<código>`, em três partes iguais no computador, com letras do mesmo tamanho (o João testou 25 / 50 / 25 e não gostou); títulos no centro e o bloco de código também no meio da coluna (`--bloco`), com as linhas alinhadas à esquerda; até 1100px ficam uma embaixo da outra.
- No `<código>`, cada tecnologia tem o logo na frente: branco parado e com a cor oficial no mouse (escolha do João, ideia 2 com as cores da 1, de `ideias-codigo.html`). Os arquivos ficam em `logos/`, em par: `nome.svg` (branco) e `nome-cor.svg`. EVO e Pacto estão sem logo. Em `<ia>` ficam as IAs que o João usa (Gemini, Grok, Claude e GPT, lista dele); o Groq, que é outra coisa, aparece só no projeto Chat com IA.
- "Fale comigo": o globo com a linha do Git em pontos. Cada branch sai de um lugar do mundo e faz merge em Fortaleza; clicar no globo abre um. Escolhido pelo João entre as ideias de `ideias-contato.html` (é a 26). As mãos só aparecem na abertura quando o 3D não carrega.
- Os desenhos em pontos ficam em `FORMAS`, no script. No computador, passar o mouse em um projeto do menu mostra o desenho dele no monitor da esquerda.
- Os projetos não ficam na rolagem da página. Clicar em um faz a câmera entrar no monitor e abre o projeto por cima (`<dialog id="janela">`). Cada um tem link próprio, como `index.html#p-grc`.
- Cantos da abertura: nada em cima; "Projetos" e a lista deles embaixo à direita; Sobre mim, Fotos e Fale comigo embaixo à esquerda (o João mandou tirar "Fortaleza" e a hora) (e-mail e LinkedIn ficam só no "Fale comigo"). A letra é a Doto (matriz de pontos), a ideia 3 de `ideias-textos.html`. O João mandou tirar o bloco com nome e apresentação; o nome continua no `<h1 class="escondido">`, para leitor de tela e buscador.
- Cada projeto abre com prévia (pedido do João): a tela grande e, ao lado, a lista de funções; a página trava e, conforme desce, cada tela sobe por cima da anterior e a linha laranja da lista enche (ideia do "Como começar" de topupacademia.com.br); clicar em uma função vai até a tela dela, clicar na tela amplia. As imagens ficam em `telas/` e são dos sistemas de verdade, abertos no computador com o banco trocado por dados inventados (nomes como "Marina Exemplo" e "Unidade Exemplo"). Nunca usar tela com dado real.
- No Chat com IA dá para testar o Gerentinho, só com as respostas prontas do sistema. No Índice em Java o programa roda na página, refeito em JavaScript: mudar o texto ou as palavras refaz o índice.
- Celular (até 820px) tem posicionamento próprio, pedido do João: na abertura fica só a cena, e três tracinhos no alto abrem o menu (`<dialog id="menu">`) com as abas "Projetos" e "Sobre mim", cada uma com os seus tópicos (projeto novo entra também nesse menu); nos projetos, a tela em pé (imagens de `telas/cel/`, mesmos nomes de `telas/`) e uma função por vez, com barrinhas como nos stories. Imagem nova de projeto precisa das duas versões.
- O que está em `[data-fora]` não entra na busca do site.
- Para adicionar um projeto: um desenho em `FORMAS`, um item no menu e um `<article class="projeto" data-forma="...">` dentro da janela, com a `.mostra` (tela e funções) e as imagens em `telas/`.
- O índice remissivo virou um dos projetos, com uma busca que diz onde a palavra aparece no site e acende ela.
- Referências do João: jhey.dev (principal), seyi.dev, adhamdannaway.com e hyperstudio.org (mãos em pontos). Inspirar, não copiar.
- Na parede, dos lados do quadro: prateleira (câmera, capacete e controle) à esquerda e janela com a lua e o mar à direita. Escolhidas pelo João em `ideias-parede.html`, que tem 30 ideias.
- Cópias guardadas: `index-antigo.html` (primeira versão), `index-maos.html` (abertura com as mãos) `index-rolagem.html` (projetos na rolagem) e `index-duas-telas.html` (antes dos três monitores). `ideias.html` tem as 10 ideias de abertura; a escolhida foi a 10.

## Regras de conteúdo
- Não inventar informação, número, link ou depoimento.
- O TOP UP GRC está em fase de testes. Não escrever que está em uso.
- O Marmokle está prestes a entrar em uso (dezembro de 2026). O chat com IA dele é só um plano: não escrever que já existe.
- João gosta de games, Fórmula 1, carros e praia, e é fotógrafo e filmmaker. No "Sobre mim" não falar de estágio ou vaga (pedido dele).
- Java e Spring Boot já entram como conhecimento (pedido do João). Inglês é avançado e espanhol é intermediário.
- Não publicar telefone, nem dados ou telas reais de alunos da academia.

## Falta fazer
1. João revisar os textos.
2. Atualizar o texto do Marmokle quando ele entrar em uso e quando a IA ficar pronta.
3. Colocar no site o link do repositório (já existe: github.com/joaoxINN/portfolio).
4. Publicar na Vercel.
