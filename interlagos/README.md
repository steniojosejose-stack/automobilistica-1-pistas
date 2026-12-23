# 🇧🇷 Autódromo José Carlos Pace — Interlagos F1 (Edição Ultra-HD — 11 Partes Modulares)

Modelo 3D **Ultra-HD** completo do **Autódromo de Interlagos (São Paulo, Brasil)** para o jogo **Automobilística 1**, modelado no **Blender 4.0.2** com:

- **Satélite Esri Zoom-18 em 8K real no solo** (dividido em 4 quadrantes contínuos 4K PNG PBR sem emenda + horizonte de 6,8 km de São Paulo).
- **Relevo real de São Paulo (AWS Terrarium DEM)** com os **43,0 m de desnível vertical** reais entre a Reta dos Boxes e a Descida do Lago.
- **Traçado oficial GPS da F1 (`4.309 m`, anti-horário)**, **Grid de 20 carros**, **Pit Lane completo com 20 boxes em L** e **Kartódromo Ayrton Senna 3D real (OSM)**.
- **Detalhes onboard autênticos** (referenciados em frames de onboards e drones de Interlagos): zebras brasileiras verde-amarelo-branco 3D, tartarugas amarelas nos ápices, escapes bicolores verde-esmeralda/azul, triângulo vermelho do pit entry, barreiras de pneus 3D, alambrado FIA alpha com postes inclinados e placas de frenagem `150 / 100 / 50m`.
- **Arquitetura icônica de Interlagos**: prédio dos Boxes (316 m, 16 arcos brancos em abóbada), 10 consoles de equipe no Pit Wall, Torre de Controle, Passarela do S do Senna, 3 pórticos F1 com luzes de largada, 14 caminhões F1 e 10 tendas brancas no paddock.
- **Arquibancadas B/M (`SÃO PAULO — THE WORLD MEETS HERE`), A, R/S/H, G e Q**, 398 torcedores 3D, 8 telões de LED e 28 torres de refletores.
- **4.500 edificações reais de São Paulo (OpenStreetMap)** + **Lago de Interlagos** + **710 árvores 3D da Mata Atlântica** + **1.590 instâncias 3D Poly Haven** (grama, samambaias e pedras).

---

## 📦 Arquivos Nesta Pasta (`958,65 MiB` / `1.005,22 MB` nas 11 Partes `.glb`)

Todos os arquivos ficam abaixo de **96 MB (`< 92 MiB`)** para respeitar o limite do GitHub e aliviar o carregamento modular na engine.

| Parte | Arquivo | Conteúdo | Tamanho |
|---|---|---|---:|
| 1 | `interlagos_p01_pista_asfalto_4k.glb` | Pista F1 4.309m, Pit Lane, Kartódromo 3D, Grid de largada e Asfalto 4K PBR | 89,74 MB (85,58 MiB) |
| 2 | `interlagos_p02_zebras_escapes_barreiras.glb` | Zebras BR, tartarugas, escapes verde/azul/vermelho, muros, pneus 3D, alambrado FIA e placas `150/100/50m` | 88,87 MB (84,75 MiB) |
| 3 | `interlagos_p03_boxes_torre_passarela.glb` | Prédio dos Boxes (16 arcos brancos), Torre, 10 consoles Pit Wall, Passarela, Pórticos, Caminhões e Tendas | 88,45 MB (84,35 MiB) |
| 4 | `interlagos_p04_arquibancadas_torcida_teloes.glb` | Arquibancadas B/M (`SÃO PAULO`), A, R/S/H, G, Q, 398 espectadores 3D, 8 telões LED e 28 refletores | 93,05 MB (88,74 MiB) |
| 5 | `interlagos_p05_terreno_satelite_q1_nw.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante NW | 94,12 MB (89,76 MiB) |
| 6 | `interlagos_p06_terreno_satelite_q2_ne.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante NE | 91,34 MB (87,11 MiB) |
| 7 | `interlagos_p07_terreno_satelite_q3_sw.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante SW | 95,09 MB (90,69 MiB) |
| 8 | `interlagos_p08_terreno_satelite_q4_se.glb` | Terreno DEM + Satélite Zoom-18 4K — Quadrante SE | 95,48 MB (91,06 MiB) |
| 9 | `interlagos_p09_terreno_saopaulo_horizonte_lago.glb` | Horizonte 6,8 km de São Paulo 4K + Lago de Interlagos PBR | 92,39 MB (88,11 MiB) |
| 10 | `interlagos_p10_cidade_saopaulo_osm_3d.glb` | 4.500 edificações reais de São Paulo (casas, paddock e torres) | 85,20 MB (81,25 MiB) |
| 11 | `interlagos_p11_mata_atlantica_flora_3d.glb` | 710 árvores 3D Mata Atlântica + 1.590 instâncias 3D Poly Haven (gramas, samambaias e pedras) | 91,49 MB (87,25 MiB) |
| Fonte | `interlagos_f1_blender.blend` | Projeto nativo do Blender 4.0.2 com todas as 47 malhas nomeadas | 28,39 MB (27,08 MiB) |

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

> **Dica de colisão e performance:** Use `interlagos_p01_pista_asfalto_4k.glb` e `interlagos_p02_zebras_escapes_barreiras.glb` para colisão de pneus/barreiras, e carregue as partes `p05`–`p11` em streaming ou LOD conforme a distância da câmera.
