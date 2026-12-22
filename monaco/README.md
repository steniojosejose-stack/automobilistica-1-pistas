# Circuit de Monaco — 4K PBR (Modelado no Blender 4.0.2)

Reconstrução fotorrealista do **Circuito de Mônaco (Monte-Carlo F1 GP — 3.337 m, 19 curvas)** combinando **dados reais de satélite 4K (Esri)**, **relevo 3D real (AWS Terrarium DEM até 1.132 m)**, **traçado oficial GPS (`bacinger/f1-circuits`)**, **1.078 prédios e 35 píeres reais do OpenStreetMap**, **texturas 4K/2K PBR CC0 (Poly Haven)** e modelagem completa no **Blender 4.0.2**.

Dividida em **3 arquivos `.glb` modulares leves (< 80 MB cada)** compartilhando exatamente a **mesma origem `(0, 0, 0)`**:

| Parte | Arquivo | Conteúdo |
| :--- | :--- | :--- |
| **1** | `monaco_parte1_circuito_f1_porto.glb` | Circuito F1 3,33 km em asfalto 4K, grid de 20 carros, zebras 3D, Armco, barreiras `MONACO GP`, redes FIA, pórtico com semáforo, Túnel Louis II com galeria marítima, Cassino de Monte-Carlo, Port Hercule, 38 superiates de luxo, Piscina Olímpica Rainier III, boxes F1 e 6 arquibancadas |
| **2** | `monaco_parte2_cidade_predios_flora.glb` | Todos os **1.078 prédios reais de Mônaco** (fachadas Belle Époque, ocre, terracota e torres modernas de vidro + telhados 3D), 135 palmeiras mediterrâneas, 240 pinheiros com folhagem 3D e 94 postes Monte-Carlo (Poly Haven) |
| **3** | `monaco_parte3_terreno_satelite_mar.glb` | Relevo 3D real da bacia de Mônaco (Satélite Esri 4K Zoom 17), montanhas da Riviera / Tête de Chien até 1.132 m (Satélite 4K Zoom 14) e Mar Mediterrâneo PBR |

## Exemplo rápido em Three.js

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
const parts = [
  'monaco_parte1_circuito_f1_porto.glb',
  'monaco_parte2_cidade_predios_flora.glb',
  'monaco_parte3_terreno_satelite_mar.glb',
];

Promise.all(parts.map(u => loader.loadAsync(u))).then(gltfs => {
  gltfs.forEach(g => scene.add(g.scene));
});
```
