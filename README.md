# Caneca 3D personalizada

**Caneca 10 cm × 8 cm, arte cobrindo a caneca inteira (25,1 × 10 cm, 300 dpi).**

**Tudo em um arquivo:** `index.html` tem o editor com várias fotos, frases e figuras que se arrastam, aumentam e giram, fontes com prévia do estilo, cores e layout, a caneca 3D ao vivo, o mockup com marca d'água e o botão "Quero essa caneca".

## Configuração
No topo do script de `index.html`, edite o bloco `CONFIG`:

```js
const CONFIG={ marca:'Triuno Ateliê', site:'triunoatelie.com.br', whatsapp:'5521987566992', produto:'Caneca de cerâmica 325 ml' };
```

Com `whatsapp` preenchido, o botão "Quero essa caneca" abre o WhatsApp com o resumo do pedido. Ele também dispara o evento `caneca:pedido` (na própria página e via `postMessage` para o site, se estiver num iframe) com `detalhes`, `mockup` (JPG com marca d'água) e `arte` (PNG da área de impressão, sem marca d'água).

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
