# WebGIS com Leaflet - Múltiplos Mapas de Fundo

Este projeto implementa um WebGIS completo usando a biblioteca Leaflet com 3 mapas de fundo funcionais.

## Características

### 🗺️ Mapas de Fundo Disponíveis

1. **OpenStreetMap** - Mapa base padrão com informações detalhadas de ruas e pontos de interesse
2. **Imagem de Satélite (Esri)** - Imagens de satélite de alta resolução
3. **Mapa Topográfico (OpenTopoMap)** - Mapa com curvas de nível e relevo

### 🎯 Funcionalidades

- **Troca de Mapas**: Interface intuitiva para alternar entre os 3 mapas de fundo
- **Marcadores Interativos**: Pontos de referência com popups informativos
- **Coordenadas em Tempo Real**: Exibição das coordenadas do cursor
- **Clique para Coordenadas**: Clique no mapa para ver coordenadas específicas
- **Controle de Camadas**: Gerenciamento de camadas sobrepostas
- **Escala**: Controle de escala no canto inferior esquerdo
- **Centralizar**: Botão para retornar à vista inicial
- **Legenda**: Explicação dos símbolos utilizados

### 🎨 Interface

- **Design Responsivo**: Interface moderna e adaptável
- **Painel de Controle**: Localizado no canto superior direito
- **Legenda**: Posicionada no canto inferior esquerdo
- **Controles Nativos**: Zoom, pan e controles de camadas do Leaflet

## Como Usar

1. **Abra o arquivo `index.html`** em qualquer navegador web moderno
2. **Navegue pelo mapa** usando o mouse ou controles de zoom
3. **Troque o mapa de fundo** clicando nos botões no painel direito
4. **Clique nos marcadores** para ver informações detalhadas
5. **Clique no mapa** para ver coordenadas específicas
6. **Use os controles** para gerenciar camadas e centralizar o mapa

## Estrutura do Projeto

```
WEBMAP/
├── index.html          # Arquivo principal do WebGIS
├── README.md          # Este arquivo de documentação
└── data/              # Diretório para dados geográficos (se necessário)
```

## Tecnologias Utilizadas

- **Leaflet 1.9.4**: Biblioteca JavaScript para mapas interativos
- **HTML5/CSS3**: Estrutura e estilização
- **JavaScript ES6+**: Lógica de interação e funcionalidades

## Mapas de Fundo

### OpenStreetMap
- **URL**: `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`
- **Atribuição**: OpenStreetMap contributors
- **Zoom Máximo**: 19

### Imagem de Satélite (Esri)
- **URL**: `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}`
- **Atribuição**: Esri
- **Zoom Máximo**: 19

### Mapa Topográfico (OpenTopoMap)
- **URL**: `https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png`
- **Atribuição**: OpenTopoMap
- **Zoom Máximo**: 17

## Personalização

Para adicionar novos mapas de fundo:

1. Adicione uma nova entrada no objeto `basemaps`
2. Crie um novo botão no HTML
3. Atualize a função `switchBasemap()` se necessário

Exemplo:
```javascript
let basemaps = {
    // ... mapas existentes ...
    novoMapa: L.tileLayer('URL_DO_MAPA', {
        attribution: 'Atribuição',
        maxZoom: 18
    })
};
```

## Requisitos

- Navegador web moderno com suporte a JavaScript ES6+
- Conexão com internet para carregar os mapas de fundo
- Não requer instalação de dependências locais

## Licença

Este projeto utiliza dados de mapas de fontes públicas e gratuitas. Consulte as atribuições individuais de cada provedor de mapa.
