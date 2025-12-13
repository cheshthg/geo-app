# Geo App - Backend API 🌍

API desenvolvida em Node.js para suportar a aplicação de vistoria geolocalizada.
Conecta-se ao **MongoDB Atlas** para armazenar registros com foto (Base64) e coordenadas.

## 🛠️ Tecnologias
* Node.js & Express
* MongoDB Atlas (Cloud)
* Mongoose

## ⚙️ Configuração
1. Clone o repositório.
2. Instale as dependências:
   ```bash
   npm install
    ````

3.  Configure a conexão com o MongoDB no arquivo `server.js` (variável `MONGO_URI`).
4.  Inicie o servidor:
    ```bash
    node server.js
    ```
    *O servidor rodará na porta 3000.*

## 🔗 Rotas

  * **GET /api/places**: Lista todas as vistorias.
  * **POST /api/places**: Salva nova vistoria (JSON com title, description, latitude, longitude, photo).

-----

Desenvolvido por **Thiago Vinícius** 🤘
