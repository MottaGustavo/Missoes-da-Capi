# Missões da Capi

Jogo educativo que roda no navegador, para crianças de 5 a 6 anos (Educação Infantil, Pré-escola II).

**Jogar:** https://mottagustavo.github.io/Missoes-da-Capi/

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01-tela-inicial.webp" alt="Tela inicial com a Capi de capelo de formatura e o botão Jogar"></td>
    <td width="50%"><img src="docs/screenshots/02-missao-cores.webp" alt="Missão 2: arrastar cada bichinho para a cor dele"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/03-missao-sombras.webp" alt="Missão 2: levar cada figura para a sombra dela"></td>
    <td width="50%"><img src="docs/screenshots/04-missao-blocos.webp" alt="Missão 3: bater nos blocos com a picareta e contar até achar o diamante"></td>
  </tr>
</table>

## Sobre o projeto

Fizemos este jogo em grupo para a Curricularização da Extensão do curso de Sistemas de Informação da UNIFEBE, em parceria com a Secretaria Municipal de Educação de Brusque. A ideia era ter algo simples, que funcionasse nos aparelhos das escolas (Chromebook, notebook e celular).

A Capi, uma capivara, acompanha a criança por três missões (fácil, média e difícil), com 20 perguntas no total. Todas são faladas em voz alta, então a criança não precisa saber ler. Os temas são sons e sílabas, noções de espaço, matemática simples e percepção visual.

As atividades são de tocar na resposta, arrastar peças, estourar balões, raspar a tela, bater nos blocos para achar o diamante e abrir o cofre. A cada acerto a criança ganha uma estrela, e no erro a Capi pede para tentar de novo.

O jogo não guarda nem envia nenhum dado. O que a criança digita no começo fica só no navegador.

## Como foi feito

É só HTML, CSS e JavaScript, sem bibliotecas. Para rodar na sua máquina, abra a pasta com um servidor estático, por exemplo `python -m http.server`.

O código foi escrito com ajuda do Claude (Anthropic), a partir das nossas ideias, requisitos e testes. As imagens foram geradas no ChatGPT e as narrações no ElevenLabs.