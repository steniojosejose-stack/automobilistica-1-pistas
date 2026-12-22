# Automobilística 1 — Pistas (`Eiger Nordwand Swiss 4K Pro`)

Pista **Eiger Nordwand (Alpes Suíços)** corrigida e modelada no **Blender 4.0.2** com texturas **4K PBR**, dividida em **4 arquivos `.glb` modulares (< 97 MB cada)** para aliviar a pressão de memória, permitir carregamento paralelo/streaming e caber diretamente no GitHub sem limites.

> Todos os 4 arquivos compartilham exatamente a **mesma origem de mundo `(0, 0, 0)`** — basta carregar os 4 na mesma cena (Three.js, Unity, Godot, Unreal ou Blender) que a pista completa de ~400 MB se encaixa com precisão milimétrica.

## Arquivos da Pista (4 Partes Modulares)

| Parte | Arquivo | Tamanho | Conteúdo |
| :--- | :--- | ---: | :--- |
| **1** | `parte1_circuito_e_estruturas.glb` | 96,9 MB | Asfalto 4K, zebras 3D, brita, guard-rails, viadutos, Ponte Coberta Suíça (`Holzbrücke`), interior/luzes do túnel, pórtico `EIGER NORDWAND` + semáforo, Chalé de Controle, Arquibancada, placas de curva, cercas, vila e trem originais |
| **2** | `parte2_vale_grama_e_flora3d.glb` | 93,6 MB | Terreno do vale (grama verde esmeralda 4K + vertex colors), 4.510 árvores originais preservadas, tufos de grama 3D, samambaias e flores alpinas 3D (Poly Haven) |
| **3** | `parte3_rochas_pinheiros_e_montanha_nw.glb` | 95,5 MB | Paredões e rochas 4K, encosta de rocha e portais do túnel, fundações da ponte, 340 Pinheiros Suíços 3D de 18 camadas (Blender), 68 pedras com musgo 3D e Montanhas Noroeste 4K |
| **4** | `parte4_alpes_nevados_eiger.glb` | 96,7 MB | Quadrantes nevados dos Alpes Suíços em 4K (`montanhas_01`, `montanhas_10` e o paredão nevado do Eiger / Mönch / Jungfrau `montanhas_11`) |

Extras incluídos:
- `eiger_nordwand_blender.blend` — arquivo nativo do **Blender 4.0.2** com as estruturas e pinheiros modelados.
- `CREDITOS.txt` — créditos completos de relevo SRTM, texturas e modelos CC0 (Poly Haven) e árvores originais.

## Exemplo rápido de carregamento em Three.js

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
const parts = [
  'parte1_circuito_e_estruturas.glb',
  'parte2_vale_grama_e_flora3d.glb',
  'parte3_rochas_pinheiros_e_montanha_nw.glb',
  'parte4_alpes_nevados_eiger.glb',
];

Promise.all(parts.map(url => loader.loadAsync(url))).then(gltfs => {
  gltfs.forEach(g => scene.add(g.scene));
});
```
