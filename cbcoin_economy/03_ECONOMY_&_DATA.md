# 🪙 AMANDA V4.0 - ECONOMY & DATA SYSTEM (CBCoin)

Este documento é o manual definitivo da economia **CBCoin (R$)** e do modelo de dados da Amanda V4.

---

## 1. O Ecossistema CBCoin
O CBCoin é uma economia viva baseada na ambientação do Rio de Janeiro, com classes dinâmicas e multiplicadores de mercado.

### A. Classes Dinâmicas
O sistema classifica o usuário automaticamente com base no comportamento:
- 🧑‍🌾 **Trabalhador**: Foco em `!trabalhar`. Recebe bônus de salário.
- 🥷 **Criminoso**: Foco em `!roubar`/`!assaltar`. Maior lucro em crimes, mas alvo constante de multas.
- 👔 **Empresário**: Possui empresa ativa. Foco em renda passiva e upgrade de infraestrutura.

### B. Multiplicador de Mercado (MarketService)
A economia oscila entre **BOOM 🚀** e **CRISE 📉** (0.7x a 1.5x), afetando todos os ganhos de trabalho, pesca e empresas em tempo real.

---

## 2. Sistema de Renda e PvP
- **Ciclos de Reset (3x/dia)**: Todos os limites e comandos resetam às **08:00h, 13:00h e 20:00h** (Brasília).
- **Trabalho Diário**: Ganho base + Streak Bonus (+R$ 10/dia acumulativo).
- **Empresas (Renda Passiva)**: Rendimento acumulado por até 24h.
- **PvP (Crimes)**: `!roubar`, `!assaltar`, `!sequestrar`, `!hackear`.
    - **Defesa**: Itens como Capacete, Colete e Carro Blindado reduzem a chance de sucesso do atacante.
    - **Seguro Carioca**: Proteção 100% que consome o item após o primeiro ataque.

---

## 3. Modelo de Dados & Persistência (RYB)

Para garantir performance extrema, a V4 utiliza a técnica **Read-Your-Buffer (RYB)**.

1.  **Atomicidade**: Operações financeiras nunca usam `save()`. Usam `$inc` e `$set` atômicos no MongoDB.
2.  **RAM Buffer**: Ganhos rápidos (XP/Coins) são acumulados em memória.
3.  **Sync Batch**: O `EconomyCore` realiza o `bulkWrite` para o MongoDB a cada 60s, reduzindo drasticamente o IO.
4.  **Consistency Check**: Ao ler um saldo, o sistema soma: `Saldo_DB + Saldo_RAM_Buffer`.

### Schema Principal (User/Economy)
```javascript
{
  userId: String,      // Normalized JID/LID
  coins: Number,       // Saldo em carteira
  bank: Number,        // Saldo bancário protegido
  xp: Number,          // Experiência total
  level: Number,       // Nível atual
  inventory: Map,      // Itens { itemId: { durabilidade, expires } }
  stats: { totalEarned, totalRobbed, workCount }
}
```

---

## 4. Gestão de Identidade (LID Ready)
- **Agnosticismo**: O sistema vincula dados ao ID normalizado.
- **Mapeamento**: O `LidMap` associa PNs (Phone Numbers) a LIDs em tempo real, garantindo que o usuário não perca dados ao trocar de dispositivo ou usar contas vinculadas.

---
*Manual de Economia e Dados Amanda V4 - Engenharia de Valor.*
