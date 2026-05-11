# 💸 FLUXO MONETÁRIO CBCOIN: O CAMINHO DO DINHEIRO (V4)

Este documento audita o destino de cada centavo movimentado na economia da Amanda V4. Aqui você entende quem ganha, quem perde e como o sistema se sustenta (burn/tax).

---

## 🏦 1. ENTIDADES FINANCEIRAS

| Entidade | Papel | Onde mora o dinheiro? |
| :--- | :--- | :--- |
| 💳 **Carteira** | Liquidez imediata. | Saldo do usuário (Vulnerável a Roubo/Assalto). |
| 🏦 **Banco** | Proteção e digital. | Saldo do usuário (Vulnerável a Hackear/Invadir). |
| 🏛️ **Bacen (BC)** | O Estado / Sistema. | Cofre central (`!banco`). Recebe impostos legais. |
| 🏴‍☠️ **Rocinha** | O Crime / Facção. | Cofre da facção (`!favela`). Recebe "arrego" de crimes. |
| 🗑️ **O Limbo (Burn)** | Destruição de Moeda. | Dinheiro que sai de circulação (Taxas de perda). |

---

### 📊 2. AUDITORIA DE COMANDOS (CASH FLOW)

### 🌾 A. FARM E RENDA (Entrada de Moeda no Sistema)
| Comando | Origem | Destino | Taxa (Burn/Central) |
| :--- | :--- | :--- | :--- |
| `!trabalhar` | 🏛️ Sistema | 💳 Carteira | 5% p/ Bacen (Imposto de Renda) |
| `!pescar` | 🏛️ Sistema | 💳 Carteira | 5% p/ Bacen (Licença de Pesca) |
| `!minerar` | 🏛️ Sistema | 💳 Carteira | 5% p/ Bacen (Royalty de Minério) |
| `!caixa` | 🏛️ Sistema | 💳 Carteira | 0% (Gratificação Isenta) |
| `!auxilio` | 🏛️ Sistema | 💳 Carteira | 0% (Benefício Social) |
| `!empresa` | 🏛️ Sistema | 📦 Cofre Empresa | 3% p/ Bacen (CSLL/ISS) |

### 🧬 D. EVOLUÇÃO E LIFESTYLE (Saída / Queima de Moeda)
| Comando | Custo | Destino | Objetivo |
| :--- | :--- | :--- | :--- |
| `!estudar` | R$ 150 | 🏛️ Sistema (Burn) | Ganho de **XP Massivo** |
| `!beber` | R$ 50 | 🏛️ Sistema (Burn) | Chance de XP ou Ressaca |
| `!fumar` | R$ 30 | 🏛️ Sistema (Burn) | Pequeno XP imediato |
| `!prestigio` | R$ 100.000 | 🏛️ Sistema (Burn) | Reset Lvl 50 + Bônus 5% |
| `!empresa nome`| R$ 5.000 | 🏛️ Sistema (Burn) | Customização de Marca |

### 🥷 B. CRIMES E PvP (Movimentação entre Usuários)
| Comando | Origem (Vítima) | Destino (Ladrão) | Taxa p/ Bacen | Taxa p/ Rocinha | Taxa de Perda (Burn) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `!roubar` | 💳 Carteira | 💳 Carteira | 0% | 15% (O Arrego) | 5% (Extravio) |
| `!assaltar` | 💳 Carteira | 💳 Carteira | 0% | 20% (O Arrego) | 0% |
| `!arrastao` | 🏛️ Sistema | 💳 Carteira | 0% | 25% (O Arrego) | 0% |
| `!hackear` | 🏦 Banco | 💳 Carteira | 10% (Justiça) | 5% (O Arrego) | 0% |
| `!invadir` | 🏦 Banco | 💳 Carteira | 10% (Justiça) | 5% (O Arrego) | 0% |
| `!sequestrar` | 💳 Carteira | 💳 Carteira | 0% | 5% (O Arrego) | 0% |
| `!doar (PIX)`| 💳 Carteira | 💳 Carteira | 3% (Taxa Transf) | 0% | 0% |

### 🎰 C. JOGOS E APOSTAS (Risco e Casa)
| Comando | Se Ganhar | Se Perder | Destino da Perda |
| :--- | :--- | :--- | :--- |
| `!dado` | User + Profit | User - Aposta | 10% p/ Bacen (Casa) |
| `!jokenpo` | User + Profit | User - Aposta | 10% p/ Bacen (Casa) |
| `!rinha` | User + Profit | User - Aposta | 20% p/ Rocinha (Dono do Galo) |
| `!investir` | User + Profit | User - Perda | 🏛️ Sistema (Burn) |

---

## 🧬 3. MAPA VISUAL DO FLUXO (DIAGRAMA)

```mermaid
graph TD
    System((🏛️ ENGINE V4)) -- "Pagamento" --> Wallet[💳 Carteira User]
    Wallet -- "Depósito" --> Bank[🏦 Banco User]
    
    subgraph "👤 Ciclo do Usuário"
        Wallet
        Bank
    end

    Wallet -- "!trabalhar / !pescar (5%)" --> Bacen[🏛️ Banco Central]
    Wallet -- "!loja / !comprar (10%)" --> Bacen
    Wallet -- "!doar (3%)" --> Bacen

    subgraph "🚩 O Submundo"
        Rocinha[🏴‍☠️ Cofre da Rocinha]
    end

    Wallet -- "!roubar (15%) / !assaltar (20%)" --> Rocinha
    Wallet -- "!arrastao (25%)" --> Rocinha
    Bank -- "!hackear / !invadir (5%)" --> Rocinha
    Wallet -- "!rinha (20% da perda)" --> Rocinha

    Rocinha -- "!favela (Roubo ao Cofre)" --> Criminal[🥷 Criminoso Sortudo]
    Bacen -- "!bacen (Assalto ao BC)" --> Criminal

    Wallet -- "Apostas Perdidas / Taxa Roubo (5%)" --> Limbo{🗑️ Queima de Moeda}
```

---

## 📜 4. REGRAS DE TRIBUTAÇÃO (TAX SERVICE)

- **Imposto de Renda (5%):** Aplicado sobre todo o trabalho honesto (`!trabalhar`, `!pescar`, `!minerar`).
- **IOF Digital (3%):** Aplicado em transferências diretas (`!doar`).
- **Arrego da Facção:**
    - **Arrastão:** 25% (Taxa máxima para proteção da facção).
    - **Assalto:** 20% (Taxa de operação urbana).
    - **Roubo:** 15% (Mais 5% de queima/perda por extravio).
- **Taxa de Justiça (10%):** Retida pelo Banco Central em crimes digitais (`!hackear`, `!invadir`) para "custos operacionais".
- **Comércio de Armas (20%):** 10% p/ Bacen (Legal) e 10% p/ Rocinha (Ilegal/Tráfico).

---
*Este mapa monetário garante que a Amanda V4 tenha uma economia saudável, evitando a inflação infinita.*
