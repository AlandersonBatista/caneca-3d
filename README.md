# Caneca 3D personalizada

Simulador 3D de caneca: envie uma imagem e veja a arte aplicada numa caneca de cerâmica realista (Three.js).

- Layout: só frente, frente e verso ou 360°
- Texto com fontes e cores
- Cor do corpo, do interior/alça, acabamento brilhante ou fosco
- Gera imagem PNG do mockup

## Usar em outro sistema

```html
<iframe src="https://alandersonbatista.github.io/caneca-3d/"
        style="width:100%;height:900px;border:0"
        allow="fullscreen"></iframe>
```

## Integração com o editor do site (postMessage)

Use `?embed=1` no iframe para esconder o título e os campos de arte/texto (a arte vem do editor do site):

```html
<iframe id="caneca" src="https://raw.githack.com/AlandersonBatista/caneca-3d/main/index.html?embed=1"
        style="width:100%;height:900px;border:0"></iframe>
```

A caneca avisa quando está pronta: `{type:'caneca:ready'}`. Depois disso, o site envia:

| Mensagem | Campos |
|---|---|
| `caneca:art` | `image` (data URL PNG/JPG do canvas do editor), `mode` (`front`, `both`, `wrap`), `scale` (30–140) |
| `caneca:text` | `text`, `font`, `color` |
| `caneca:color` | `body`, `inner` (cores hex), `finish` (`gloss`, `matte`) |
| `caneca:view` | `view` (0 frente, 1 lado, 2 verso, 3 alça) |
| `caneca:snapshot` | pede o PNG do mockup; resposta `{type:'caneca:snapshot', image}` |

```js
const caneca = document.getElementById('caneca');
function enviarArte(canvasDoEditor) {
  caneca.contentWindow.postMessage(
    { type: 'caneca:art', image: canvasDoEditor.toDataURL('image/png'), mode: 'front' }, '*');
}
window.addEventListener('message', e => {
  if (e.source !== caneca.contentWindow) return;
  if (e.data?.type === 'caneca:ready') enviarArte(document.querySelector('#canvas-do-editor'));
  if (e.data?.type === 'caneca:snapshot') { /* e.data.image = PNG do mockup */ }
});
// chame enviarArte(...) toda vez que a arte do editor mudar
```

Exemplo funcionando: `exemplo-integracao.html`.
