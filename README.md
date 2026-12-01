# Pintura Interna IBotic: Guia Visual do Teste de Processo

Página que documenta, passo a passo e com fotos e vídeo, um teste de **pintura interna** de uma peça na máquina de pintura da fábrica (a IBotic). O objetivo é validar o preparo e a pintura da peça dentro de casa, mantendo a superfície uniforme e uma folga de 5 mm entre as partes. Foi criado a partir de uma necessidade real do meu trabalho na área de qualidade industrial.

🔗 **[Ver a página ao vivo](https://qualidadeornare10-oss.github.io/Processos-Internos/)**

## O que a página mostra

**Parte 1: Preparação da peça**

1. **Lixação e pré-acabamento:** remoção dos riscos de usinagem e nivelamento da superfície, com lixadeira pneumática rotativa e lixas de granulações diferentes. A página registra também um relevo na superfície que ainda precisa de investigação da causa raiz.
2. **Montagem e limpeza:** colocação dos pinos, montagem do painel com as laterais mantendo 5 mm de folga (para a tinta não acumular nas frestas) e limpeza do lado a pintar com ar comprimido.

**Parte 2: Pintura na IBotic**

1. **A máquina e os parâmetros:** como a máquina funciona (esteira, cabine e cabeçote com bico) e onde os parâmetros são ajustados. O aviso na página deixa claro que ainda não existe uma receita fixa para essa peça.
2. **Peça na esteira e pintura:** a peça preparada entrando na máquina, com vídeo do cabeçote passando sobre ela.
3. **Retirada e resultado:** retirada cuidadosa, secagem antes de pintar a outra face e o resultado: peça totalmente pintada, com a folga de 5 mm preservada.

São cerca de 18 fotos, em carrossel dentro de cada etapa, e 1 vídeo, todos com legenda em português. A foto do relevo é ilustrativa e foi editada com IA, como a própria página informa.

## Como visualizar

Pelo link acima, ou localmente: baixe o repositório, rode `python3 -m http.server` na pasta e abra `index.html` no navegador para escolher a máquina. Alguns navegadores bloqueiam os scripts quando o arquivo é aberto direto (`file://`).

## Estrutura

| Item | Descrição |
|---|---|
| `index.html` | Página inicial: o operador escolhe a máquina (QR code aponta para cá) |
| `ibotic.html` | Processo da IBotic (pintura interna), com o conteúdo e o layout |
| `maclinea/` | Processo da Lixadeira Maclinea, fotos e o aviso em PDF |
| `media/` | Fotos e vídeo do teste |
| `assets/` | Arquivos de apoio da página (imagens e vídeo) |
| `support.js` e `vendor/` | Código que faz a página funcionar (React); não faz parte do conteúdo |

## Tecnologias

HTML · CSS · JavaScript (React) · GitHub Pages. O layout foi montado numa ferramenta de design visual e exportado como página.
