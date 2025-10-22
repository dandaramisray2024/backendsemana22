# 🌍 Monitor de Câmbio - GlobalFinance

Projeto desenvolvido como parte da atividade **"O Monitor de Câmbio da GlobalFinance"**, com o objetivo de construir um back-end simples em **Node.js/Express** que realiza:
- Consulta de taxas de câmbio em tempo real via **API externa**.
- Validação de país de origem através de um **SDK simulado**.

## 🚀 Tecnologias Utilizadas
- Node.js
- Express.js
- Axios
- API pública de câmbio: [Exchangerate-API](https://www.exchangerate-api.com/)

## 🔧 Como Executar
1. Instale as dependências:
   ```bash
   npm install
   ```
2. Substitua sua chave da API no arquivo `server.js`.
3. Execute o projeto:
   ```bash
   node server.js
   ```
4. Teste:
   - http://localhost:3000/validar-pais/BR
   - http://localhost:3000/cotacao/USD/BRL

## 🧩 Integração com a API de Câmbio
- **API:** Exchangerate-API
- **Método:** GET
- **Parsing:** `data.conversion_rates[target]`

## 🧠 Uso de SDK
A função `validarPaisSDK()` simula um SDK real, simplificando a integração e abstraindo a lógica de comunicação com serviços externos.

## ☁️ Hospedagem na Nuvem
Recomendado: **AWS EC2** (maior controle e flexibilidade).

## 👨‍💻 Autor
**Dandara Domingos dos Santos**  
Fintech GlobalFinance — Monitor de Câmbio 💱  
2025
