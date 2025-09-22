# 🌤️ Copiloto Inteligente com Previsão do Tempo — Microsoft Copilot Studio + Power Automate

Este projeto demonstra como criar um copiloto funcional usando o **Microsoft Copilot Studio**, integrando-o ao **Power Automate** para consultar a previsão do tempo com base na cidade informada pelo usuário.

---

## 🚀 Funcionalidades

- Interação por linguagem natural
- Consulta de clima em tempo real via API do OpenWeatherMap
- Respostas personalizadas com temperatura, umidade e descrição do tempo
- Fluxo reutilizável e expansível para outros serviços

---

## 🧠 Estrutura do Copiloto

### Tópico: `Previsão do Tempo`

**Frases de gatilho:**
- “Qual a previsão do tempo?”
- “Vai chover hoje?”
- “Como está o clima em [cidade]?”
- “Me diga o tempo em Joinville”

**Fluxo de conversa:**
1. Pergunta: “Claro! Para qual cidade você quer saber a previsão?”
2. Variável: `cidade`
3. Chamada ao Power Automate: `BuscarPrevisaoTempo`
4. Resposta:
