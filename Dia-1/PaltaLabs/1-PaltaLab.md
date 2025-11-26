# Introducción a Proyectos en Stellar
**Workshop PaltaLabs - DevConnect Buenos Aires 2025**

---

## 🏢 PaltaLabs

Equipo de desarrollo enfocado en construir infraestructura DeFi sobre Stellar/Soroban.

**Proyectos principales:**
- Soroswap Finance
- DeFindex

**Contacto:**
- Twitter: @PaltaLabs
- GitHub: paltalabs

---

## 🔄 Soroswap Finance

### ¿Qué es?
El primer DEX (Exchange Descentralizado) y agregador de liquidez construido sobre Soroban (la plataforma de smart contracts de Stellar).

### Componentes principales:

#### 1. **Soroswap AMM** 🚀
- Permite intercambiar tokens o aportar liquidez
- Usa la fórmula clásica de UniswapV2: `x * y = k`

**Contratos clave:**
- **Pair Contract**: Ejecuta swaps con la fórmula x*y=k
- **Factory Contract**: Despliega nuevos pares de trading
- **Router Contract**: Maneja swaps, liquidez y creación de pares

#### 2. **Soroswap Aggregator** ⚡
- Optimiza swaps dividiendo órdenes entre múltiples AMMs
- Conecta con: Soroswap AMM, Phoenix, Aqua
- **Flujo**: Recibe solicitud → ejecuta swaps múltiples → consolida resultados
- Incluye adaptadores integrados para cada DEX

#### 3. **Swap Route API** 🧠
- Calcula la mejor ruta y precio para tu swap
- API pública: `api.soroswap.finance/docs`

**Funcionalidades del API:**
- 🔍 Obtener cotizaciones y mejores rutas
- 📊 Acceder a datos de pools y tokens
- 📨 Generar XDRs listos para ejecutar
- 🚀 Habilitar transacciones sin gas (vía LaunchTube)
- 🛠 SDK de TypeScript disponible

---

## 💰 DeFindex

### ¿Qué problema resuelve?

**Los desafíos actuales:**
1. Es demasiado técnico integrar DeFi
2. Es difícil gestionar el riesgo y monetizar
3. Requiere mucho tiempo diversificar

### La solución DeFindex

**Yield plug-and-play para wallets**
- Software plug and play
- Ganas cuando tus usuarios ganan
- Sin complejidad cripto

### Componentes clave:

#### 1. **Estrategias** 🧩
Smart contracts que conectan con protocolos DeFi y automatizan acciones para generar yield.

**Ejemplo: Estrategia de Auto-Compound en Blend**
```
1. Prestar USDC
2. Ganar recompensas BLND de Blend
3. Cosechar recompensas BLND
4. Intercambiar BLND por USDC (usando Soroswap)
5. Prestar más USDC
6. Repetir el ciclo
```

#### 2. **Vaults** 🏦
Smart contracts que funcionan como cuentas de ahorro que generan rendimiento.
- Soportan múltiples activos y estrategias
- Permiten a las wallets ganar una parte del yield de usuarios

**Roles en el Vault:**
- **Manager**: Control total (excepto retirar fondos de usuarios)
- **Rebalance Manager**: Solo puede rebalancear
- **Fee Receiver**: Distribuye y recibe comisiones
- **Emergency Manager**: Para situaciones de emergencia

### Flujo de trabajo:

```
┌─────────────┐
│   Vault     │
│  Contract   │
└──────┬──────┘
       │
       ├──────────────────┐
       │                  │
       ▼                  ▼
┌─────────────┐    ┌─────────────┐
│ Blend Pool  │    │ Yieldblox   │
│   + Auto    │    │    Pool     │
│ Compound    │    │   + Auto    │
│  Strategy   │    │  Compound   │
└─────────────┘    └─────────────┘
       │                  │
       └────────┬─────────┘
                │
                ▼
           💸 Fees
```

### Cómo funciona:

1. **Diversas estrategias**: Amplia gama de opciones DeFi
2. **Automatización segura**: Smart contracts manejan todo
3. **Ganancias maximizadas**: Las ganancias se reinvierten automáticamente

### Implementación:

**Para crear un Vault:**
1. Usar el Vault Factory o crear en el frontend de DeFindex
2. Invertir por primera vez (para configurar distribución automática)
3. Implementar en tu aplicación
4. ¡Cobrar comisiones!

**API de DeFindex:**
- Documentación: `api.defindex.io/docs`
- Registro: `api.defindex.io/register`

---

## 🤝 Integración Cross-Contract

### Ejemplo real: DeFindex usa Soroswap

La estrategia de Auto-Compound de DeFindex utiliza Soroswap para intercambiar tokens de recompensa (BLND) por el activo base (USDC).

**Código disponible en:**
- Uso de Soroswap: `github.com/paltalabs/defindex/.../soroswap.rs`
- Estrategia completa: `github.com/paltalabs/defindex/.../lib.rs`

---

## 📊 Recursos adicionales

- **GitHub Workshop**: github.com/paltalabs/stellar-workshop
- **Analytics Soroswap**: dune.com/paltalabs/soroswap
- **Documentación Soroswap**: docs.soroswap.finance
- **Colección Postman**: Disponible para testing de APIs

---

## 🎯 Conclusión

PaltaLabs está construyendo la infraestructura DeFi fundamental en Stellar:
- **Soroswap** proporciona liquidez y eficiencia en swaps
- **DeFindex** facilita la integración de yield para aplicaciones

Ambos proyectos trabajan juntos para crear un ecosistema DeFi completo y accesible en Soroban.

