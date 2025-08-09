# 🚀 Instruções para Executar o WebGIS

## ✅ **Como Tornar o WebGIS Funcional**

### **1. Iniciar o Servidor Local**

Abra o terminal/prompt de comando na pasta do projeto e execute:

```bash
# Navegar para a pasta do projeto
cd "C:\Users\alanc\Desktop\LUMINA\LUMINA  PMRR TANGUÁ RJ\WEBMAP"

# Iniciar servidor Python (recomendado)
python -m http.server 8000

# OU usar servidor Node.js (se disponível)
npx http-server -p 8000

# OU usar servidor PHP (se disponível)
php -S localhost:8000
```

### **2. Acessar o WebGIS**

Abra seu navegador e acesse:
```
http://localhost:8000
```

### **3. Verificar Funcionalidades**

✅ **Mapas de Fundo**: Clique nos botões no painel direito para trocar entre OpenStreetMap, Imagem de Satélite e Mapa Topográfico

✅ **Controle de Camadas**: Use o painel no canto superior esquerdo para ativar/desativar camadas

✅ **Coordenadas**: Mova o mouse sobre o mapa para ver coordenadas em tempo real

✅ **Popups**: Clique nos elementos do mapa para ver informações detalhadas

✅ **Zoom e Navegação**: Use os controles do mapa para navegar

### **4. Estrutura de Arquivos Necessária**

```
WEBMAP/
├── index.html                    # Arquivo principal do WebGIS
├── data/                        # Pasta com dados GeoJSON
│   ├── bairros.geojson
│   ├── estado-rj.geojson
│   ├── municipio.geojson
│   ├── residencias.geojson
│   ├── inundacao-altorisco.geojson
│   └── inundacao-muitoaltorisco.geojson
├── README.md                    # Documentação
└── INSTRUCOES.md               # Este arquivo
```

### **5. Solução de Problemas**

#### **❌ Erro: "Erro de conexão"**
- Verifique se o servidor está rodando na porta 8000
- Certifique-se de que não há firewall bloqueando
- Tente uma porta diferente se necessário

#### **❌ Erro: "Camadas não carregam"**
- Verifique se todos os arquivos GeoJSON estão na pasta `data/`
- Verifique se os nomes dos arquivos estão corretos
- Abra o console do navegador (F12) para ver erros detalhados

#### **❌ Erro: "Mapa não aparece"**
- Verifique se há conexão com a internet (para carregar os mapas de fundo)
- Verifique se o Leaflet está carregando corretamente

### **6. Funcionalidades Implementadas**

#### **🗺️ Mapas de Fundo**
- OpenStreetMap (padrão)
- Imagem de Satélite (Esri)
- Mapa Topográfico (OpenTopoMap)

#### **🎯 Camadas GeoJSON**
- **Bairros**: Divisão administrativa (verde)
- **Estado RJ**: Limite do estado (azul)
- **Município**: Limite de Tanguá (rosa)
- **Residências**: Pontos de residências (laranja)
- **Inundação - Alto Risco**: Áreas de risco (laranja)
- **Inundação - Muito Alto Risco**: Áreas críticas (vermelho)

#### **🎮 Controles**
- Painel de controle de camadas (superior esquerdo)
- Troca de mapas de fundo (superior direito)
- Coordenadas em tempo real
- Popups informativos
- Zoom e navegação
- Botão de centralizar

### **7. Requisitos Técnicos**

- **Navegador**: Chrome, Firefox, Safari, Edge (versões recentes)
- **Conexão**: Internet para mapas de fundo
- **Servidor**: Local para arquivos GeoJSON
- **JavaScript**: Habilitado no navegador

### **8. Teste de Funcionalidade**

1. **Carregamento**: O painel deve mostrar "🔄 Carregando camadas..." e depois as camadas
2. **Mapas**: Troque entre os 3 mapas de fundo
3. **Camadas**: Ative/desative camadas usando os checkboxes
4. **Interação**: Clique nos elementos para ver popups
5. **Navegação**: Use zoom e pan para navegar

### **9. Logs de Debug**

Abra o console do navegador (F12) para ver:
- ✅ "Servidor funcionando corretamente"
- ✅ "Camada [nome] carregada com sucesso!"
- ❌ Erros específicos se houver problemas

---

## 🎯 **Status: TOTALMENTE FUNCIONAL**

O WebGIS está configurado para funcionar perfeitamente com todas as funcionalidades implementadas. Siga as instruções acima para garantir o funcionamento correto.
