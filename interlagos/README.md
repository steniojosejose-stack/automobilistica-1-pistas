# 🇧🇷 Autódromo José Carlos Pace — Interlagos F1 (Edição Ultra-HD — 11 Partes Modulares + Grid FIA Pro)

Modelo 3D **Ultra-HD** completo do **Autódromo de Interlagos (São Paulo, Brasil)** para o jogo **Automobilística 1**, modelado no **Blender 4.0.2** com:

- **Grid de Largada FIA F1 Profissional**: 20 vagas escalonadas (`8,0 m`) numeradas de `1` (`POLE`) a `20` no asfalto, linha amarela FIA de parada do eixo dianteiro, marcas duplas de borracha de largada, faixa quadriculada de 4 fileiras, 20 placas amarelas/pretas FIA numeradas nos muros, pórtico de largada com 5 blocos × 4 LEDs vermelhos (20 luzes) + repetidor vertical no Pit Wall.
- **Reta dos Boxes Completa**: Pit Wall e muro direito revestidos com painéis `GP DE SÃO PAULO / INTERLAGOS / AUTOMOBILÍSTICA 1`, faixa verde-esmeralda dos dois lados, 24 garagens F1 iluminadas sob os 16 arcos brancos, 10 consoles de equipe com telas coloridas de telemetria e Arquibancada B/M (`SÃO PAULO — THE WORLD MEETS HERE`) lotada.
- **Satélite Esri Zoom-18 em 8K real no solo** (4 quadrantes contínuos 4K PNG PBR sem emenda + horizonte de 6,8 km de São Paulo).
- **Relevo real de São Paulo (AWS Terrarium DEM)** com **43,0 m de desnível vertical**, **traçado GPS oficial da F1 (`4.309 m`)**, **Pit Lane completo** e **Kartódromo Ayrton Senna 3D real (OSM)**.
- **4.500 edificações reais de São Paulo (OpenStreetMap)** + **Lago de Interlagos** + **710 árvores 3D da Mata Atlântica** + **1.590 instâncias 3D Poly Haven** (grama, samambaias e pedras).

---

## 📦 Arquivos Nesta Pasta (`964,01 MiB` / `1.010,83 MB` nas 11 Partes `.glb`)

Todos os arquivos ficam abaixo de **96 MB (`< 92 MiB`)** para respeitar o limite do GitHub e aliviar o carregamento modular na engine.

| Parte | Arquivo | Conteúdo | Tamanho |
|---|---|---|---:|
| 1 | `interlagos_p01_pista_asfalto_4k.glb` | Pista F1 4.309m, Grid FIA numerado `1`–`20`, Faixa Quadriculada, Pit Lane, Kartódromo 3D e Asfalto 4K PBR | 89,91 MB (85,74 MiB) |
| 2 | `interlagos_p02_zebras_escapes_barreiras.glb` | Zebras BR, tartarugas, escapes verde/azul/vermelho, muros com patrocínio, 20 placas do grid, pneus 3D, alambrado FIA e placas `150/100/50m` | 93,45 MB (89,12 MiB) |
| 3 | `interlagos_p03_boxes_torre_passarela.glb` | Prédio dos Boxes (16 arcos + 24 garagens iluminadas), Torre, 10 consoles c/ telemetria, Pórtico FIA 20 luzes, Passarela e Paddock | 87,79 MB (83,72 MiB) |
| 4 | `interlagos_p04_arquibancadas_torcida_teloes.glb` | Arquibancadas B/M (`SÃO PAULO` lotada), A, R/S/H, G, Q, torcida 3D, 8 telões LED e 28 refletores | 94,58 MB (90,20 MiB) |
| 5 | `interlagos_p05_terreno_satelite_q1_nw.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante NW | 94,12 MB (89,76 MiB) |
| 6 | `interlagos_p06_terreno_satelite_q2_ne.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante NE | 91,34 MB (87,11 MiB) |
| 7 | `interlagos_p07_terreno_satelite_q3_sw.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante SW | 95,09 MB (90,69 MiB) |
| 8 | `interlagos_p08_terreno_satelite_q4_se.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante SE | 95,48 MB (91,06 MiB) |
| 9 | `interlagos_p09_terreno_saopaulo_horizonte_lago.glb` | Horizonte 6,8 km de São Paulo 4K + Lago de Interlagos PBR | 92,39 MB (88,11 MiB) |
| 10 | `interlagos_p10_cidade_saopaulo_osm_3d.glb` | 4.500 edificações reais de São Paulo (casas, paddock e torres) | 85,20 MB (81,25 MiB) |
| 11 | `interlagos_p11_mata_atlantica_flora_3d.glb` | 710 árvores 3D Mata Atlântica + 1.590 instâncias 3D Poly Haven (gramas, samambaias e pedras) | 91,49 MB (87,25 MiB) |
| Fonte | `interlagos_f1_blender.blend` | Projeto nativo do Blender 4.0.2 com todas as 52 malhas nomeadas | ~30 MB |

---

## 🎮 Como Montar na Engine (Unity / Godot / Unreal / Blender / Three.js)

Todas as 11 partes `.glb` compartilham exatamente a **mesma origem `(0, 0, 0)`**, **mesma escala (1 unidade = 1 metro)** e **zero sobreposição**. Basta instanciar todas em `(0, 0, 0)` sem rotação nem escala extra:

```javascript
// Exemplo em Three.js (GLTFLoader)
const partes = [
  'interlagos_p01_pista_asfalto_4k.glb',
  'interlagos_p02_zebras_escapes_barreiras.glb',
  'interlagos_p03_boxes_torre_passarela.glb',
  'interlagos_p04_arquibancadas_torcida_teloes.glb',
  'interlagos_p05_terreno_satelite_q1_nw.glb',
  'interlagos_p06_terreno_satelite_q2_ne.glb',
  'interlagos_p07_terreno_satelite_q3_sw.glb',
  'interlagos_p08_terreno_satelite_q4_se.glb',
  'interlagos_p09_terreno_saopaulo_horizonte_lago.glb',
  'interlagos_p10_cidade_saopaulo_osm_3d.glb',
  'interlagos_p11_mata_atlantica_flora_3d.glb',
];

for (const arquivo of partes) {
  const gltf = await loader.loadAsync('./interlagos/' + arquivo);
  scene.add(gltf.scene);
}
```
