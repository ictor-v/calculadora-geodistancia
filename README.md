# 🌍 GeoDistância — Calculadora de Distância Geográfica

> Calcule a distância real entre dois pontos na superfície da Terra usando coordenadas de latitude e longitude.

🔗 **[Acesse o projeto ao vivo](https://calculadorageodistancia.netlify.app/)**

---

## 📌 Sobre o projeto

A maioria das ferramentas de geolocalização disponíveis na internet exige um nível técnico que afasta usuários leigos. O **GeoDistância** nasceu para resolver isso.

Uma interface limpa, direta e acessível que qualquer pessoa consegue usar para descobrir a distância real entre dois pontos no planeta — sem precisar entender nada de geodésia.

---

## ✨ Funcionalidades

- 📍 Entrada de coordenadas de latitude e longitude para dois pontos
- 📡 Botão para usar a localização atual via GPS do navegador
- 📏 Resultado em **quilômetros**, **milhas** e **azimute** (direção em graus)
- 🗺️ Visualização geográfica renderizada em **Canvas HTML5**
- 🔗 Compartilhamento por URL com os pontos preenchidos automaticamente
- 🗺️ Integração com **Google Maps** para visualizar a rota
- 📋 Copiar resultado com um clique
- ↕️ Inverter os pontos A e B
- ✅ Validação completa de coordenadas geográficas

---

## 🧮 Fórmula de Haversine

O cálculo utiliza a **Fórmula de Haversine**, que considera a curvatura da Terra para calcular a distância geodésica (linha reta sobre o globo) entre dois pontos:

```
a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)
d = 2R × atan2(√a, √(1−a))
```

Onde **R = 6.371 km** (raio médio da Terra — padrão WGS-84).

> ⚠️ A distância calculada é em **linha reta**, não pela estrada.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização e responsividade |
| JavaScript (Vanilla) | Lógica de cálculo e interatividade |
| Canvas API | Visualização geográfica |
| Geolocation API | Captura de localização do usuário |
| Clipboard API | Copiar resultado e compartilhar link |

Nenhuma dependência externa ou biblioteca de terceiros — **100% standalone**.

---

## 🚀 Como usar

### Online
Acesse diretamente: **[calculadorageodistancia.netlify.app](https://calculadorageodistancia.netlify.app/)**

### Local
```bash
# Clone o repositório
git clone https://github.com/seuusuario/calculadora-geodistancia.git

# Abra o arquivo no navegador
open index.html
```

---

## 📐 Exemplo de uso

| | Ponto A (Brasília) | Ponto B (Tóquio) |
|---|---|---|
| Latitude | -15.7801 | 35.6762 |
| Longitude | -47.9292 | 139.6503 |
| **Distância** | **≈ 18.500 km** | |

---

## 🌐 Contexto em Big Data

O cálculo de distância geodésica é amplamente utilizado em pipelines de dados:

- Enriquecimento de datasets com distância entre pontos (clientes, lojas, sensores)
- Clustering geoespacial com algoritmos **DBSCAN** e **K-means**
- Análises de mobilidade urbana e logística
- Pipelines com **GeoPandas**, **PostGIS** e **Spark Geospatial**

---

## 👨‍💻 Autor

**Victor Vinicius da Silva Costa**  
Estudante de Big Data e Inteligência Analítica — UniCV  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/seuusuario)

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, modificar e distribuir.
