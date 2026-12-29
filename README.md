# thekarmatech

Página única "dg @ the karma tech": uma cena 3D em tela cheia, feita com [three.js](https://threejs.org), com 11 mil
pontos coloridos espalhados no espaço. Cada ponto é desenhado no shader como um contorno de triângulo, quadrado,
pentágono ou círculo, e a câmera gira, aproxima e desloca com o mouse ou o toque (`OrbitControls`).

## Recap (2019)

- **18/10/2019:** único commit ("hello friend"), com a página, a cena e uma cópia do three.js.
- **Estado:** parado, sem commits desde 18/10/2019.

## Stack

- HTML e JavaScript puros, sem build nem dependências instaladas.
- three.js r109, carregado do cdnjs pelo `index.html`.
- `OrbitControls` e a cena em `hellofriend.js`.

## Como rodar

Abra o `index.html` no navegador (precisa de internet para baixar o three.js do CDN), ou sirva a pasta com qualquer
servidor estático, por exemplo:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | a página: fundo preto, título e os scripts |
| `hellofriend.js` | `OrbitControls` do three.js e a cena: pontos, cores, formas no shader e o laço de render |
| `three.min.js` | cópia local do three.js; o `index.html` não a usa, carrega a versão do CDN |

Histórico em [`CHANGELOG.md`](CHANGELOG.md).
