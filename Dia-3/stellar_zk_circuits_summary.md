# Verifying Circuits on Stellar 🔐
**Get Dangerous Under an Hour - ZK Workshop**

## 📋 Sobre el Workshop

Workshop técnico intensivo sobre cómo verificar circuitos Zero-Knowledge en Stellar, con enfoque práctico para implementar ZK en menos de una hora.

**Presentador:**
- **Pamphile "Tupui" Roy** - Principal Engineer @ The Aha Company
- Twitter: @PamphileRoy
- Website: http://theaha.co

**Objetivo:** Convertir a developers en "dangerous" (capaces y peligrosos) con ZK en Stellar en menos de 60 minutos.

---

## 🗺️ La Historia: The Journey to ZK

El workshop sigue una narrativa estructurada en 4 capítulos:

### 001 - Welcome ZK (Bienvenida a ZK)
Introducción a las primitivas criptográficas fundamentales

### 010 - The Year of ZK (El Año de ZK)
Nuevas capacidades y herramientas en Protocol 25

### 011 - DX is Key (Developer Experience es Clave)
Herramientas para empezar rápido

### 100 - Let's ZK on Stellar (Hagamos ZK en Stellar)
Implementación práctica

---

## 001 - Welcome ZK 👋

### Protocol 22: BLS12-381

**¿Qué es BLS12-381?**

BLS12-381 es una curva elíptica pairing-friendly especialmente diseñada para criptografía avanzada y ZK proofs.

**Por qué es importante:**
- ✅ Extremadamente segura (nivel de seguridad de 128 bits)
- ✅ Eficiente para pairings (operaciones matemáticas complejas)
- ✅ Estándar en la industria ZK (Ethereum 2.0, Zcash, Filecoin)
- ✅ Perfecta para verificar ZK proofs

### Uso Básico en Soroban

```rust
use soroban_sdk::Env;

let env = Env::default();
let bls12_381 = env.crypto().bls12_381();
```

**Simple y directo:** En 3 líneas tienes acceso a toda la potencia criptográfica de BLS12-381.

---

## 🗳️ Caso Práctico: Pedersen Commitment

### El Problema: Votación Anónima

**Escenario:**
Queremos registrar 2 votos de forma anónima en la blockchain, pero necesitamos poder verificar el conteo final.

**Desafíos:**
- ❌ Si guardamos los votos directamente, no hay privacidad
- ❌ Si encriptamos con clave, alguien tiene que conocer la clave
- ❌ Necesitamos privacidad SIN sacrificar verificabilidad

**Solución:** Pedersen Commitments

---

### ¿Qué es un Pedersen Commitment?

**Definición Simple:**
Es una forma de "comprometerse" con un valor sin revelarlo, pero pudiendo probarlo después.

**Analogía:**
Imagina poner tu voto en un sobre cerrado con un código secreto:
- Nadie puede ver el voto (privacidad)
- No puedes cambiar el voto después (commitment)
- Cuando sea momento de contar, revelas el código y todos verifican

**Propiedades Matemáticas:**
- **Hiding:** El valor está oculto
- **Binding:** No puedes cambiar el valor después
- **Homomorphic:** Puedes sumar commitments

---

### Implementación Paso a Paso

#### Paso 1: Preparar los Votos

```rust
// Definir los votos (1 y 2)
let vote_a = Fr::from_u256(U256::from_u128(&env, 1_u128));
let vote_b = Fr::from_u256(U256::from_u128(&env, 2_u128));

// Semillas aleatorias para ocultar (random seeds)
let seed_a = Fr::from_u256(U256::from_u128(&env, 60_u128));
let seed_b = Fr::from_u256(U256::from_u128(&env, 30_u128));
```

**Qué está pasando:**
- `Fr` = Field element (número en el campo matemático de BLS12-381)
- Los votos son 1 y 2 (simples números)
- Las seeds (60 y 30) son números aleatorios para ocultar los votos

**Por qué las seeds:**
Sin la seed, alguien podría probar todos los valores posibles (1, 2, 3...) y descubrir tu voto. La seed hace esto computacionalmente imposible.

---

#### Paso 2: Generar Puntos Generadores

```rust
// Generadores para votos
let vote_g = Bytes::from_slice(&env, b"VOTE_G");
let vote_dst = Bytes::from_slice(&env, b"VOTE_F");

// Generadores para seeds
let seed_g = Bytes::from_slice(&env, b"SEED_G");
let seed_dst = Bytes::from_slice(&env, b"SEED_F");

// Convertir a puntos en la curva
let vote_g_point = bls12_381.hash_to_g1(&vote_g, &vote_dst);
let seed_g_point = bls12_381.hash_to_g1(&seed_g, &seed_dst);
```

**Qué son los generadores:**
Son puntos base en la curva elíptica. Piénsalos como "unidades" con las que construimos nuestros commitments.

**G1:**
Es uno de los grupos de la curva BLS12-381. Todos nuestros commitments vivirán en este grupo.

**hash_to_g1:**
Convierte bytes arbitrarios en un punto válido en la curva. Es una función determinística y segura.

---

#### Paso 3: Crear los Commitments

```rust
// Commitment para voto A
// Fórmula: C = g^v * h^r (notación multiplicativa)
// En notación aditiva: C = g*v + h*r

let vote_point = bls12_381.g1_mul(&vote_g_point, &vote_a);
let seed_point = bls12_381.g1_mul(&seed_g_point, &seed_a);
let commitment_a = bls12_381.g1_add(&vote_point, &seed_point);

// Commitment para voto B
let vote_point = bls12_381.g1_mul(&vote_g_point, &vote_b);
let seed_point = bls12_381.g1_mul(&seed_g_point, &seed_b);
let commitment_b = bls12_381.g1_add(&vote_point, &seed_point);
```

**Desglose matemático:**

**Para Commitment A:**
1. `g1_mul(vote_g_point, vote_a)` = Multiplica el generador por el voto (1)
   - Resultado: Un punto que representa "1 voto"
   
2. `g1_mul(seed_g_point, seed_a)` = Multiplica el generador por la seed (60)
   - Resultado: Un punto que representa "60 de randomness"
   
3. `g1_add(vote_point, seed_point)` = Suma ambos puntos
   - Resultado: **Commitment A** = Un punto que oculta el voto 1 con randomness 60

**Mismo proceso para Commitment B** (voto 2 con randomness 30)

**Lo que se guarda on-chain:**
Solo los commitments (commitment_a y commitment_b), NO los votos ni las seeds.

---

#### Paso 4: Sumar Commitments (Propiedad Homomorphic)

```rust
// Sumar ambos commitments para obtener el commitment del total
let tally_commitment = bls12_381.g1_add(&commitment_a, &commitment_b);
```

**Magia de la homomorfía:**
```
Commitment(1) + Commitment(2) = Commitment(1+2) = Commitment(3)
```

Sin revelar los votos individuales, podemos obtener el commitment del total.

**On-chain hasta este punto:**
- commitment_a (oculta el voto 1)
- commitment_b (oculta el voto 2)
- tally_commitment (oculta el total 3)

Nadie sabe cuánto votó cada uno, solo sabemos que hay un total comprometido.

---

#### Paso 5: Verificar el Conteo (Reveal Phase)

```rust
// Recolectar información de votos y probar el conteo
// Los votantes revelan sus votos y seeds

let tally_vote_point = bls12_381.g1_mul(
    &vote_g_point, 
    &(vote_a + vote_b)  // 1 + 2 = 3
);

let tally_seed_point = bls12_381.g1_mul(
    &seed_g_point, 
    &(seed_a + seed_b)  // 60 + 30 = 90
);

let commitment_check = bls12_381.g1_add(
    &tally_vote_point, 
    &tally_seed_point
);

// Verificación
assert_eq!(commitment_check, tally_commitment);
```

**Qué está pasando:**

1. **Sumamos los votos:** 1 + 2 = 3
2. **Sumamos las seeds:** 60 + 30 = 90
3. **Creamos un nuevo commitment** con estos valores
4. **Verificamos** que coincida con el tally_commitment que guardamos antes

**Si coincide:** ✅ El conteo es correcto y los votos no se modificaron
**Si no coincide:** ❌ Alguien mintió o hubo error

---

### Flujo Completo de la Votación

```
┌─────────────────────────────────────────┐
│  FASE 1: VOTING (On-chain)              │
├─────────────────────────────────────────┤
│  Voter A: commitment_a = C(1, 60)       │
│  Voter B: commitment_b = C(2, 30)       │
│  Tally: tally_commitment = C_a + C_b    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  FASE 2: REVEAL (On-chain)              │
├─────────────────────────────────────────┤
│  Voter A revela: vote=1, seed=60        │
│  Voter B revela: vote=2, seed=30        │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  FASE 3: VERIFICATION (On-chain)        │
├─────────────────────────────────────────┤
│  Reconstruir: C(1+2, 60+30)             │
│  Comparar: ¿Coincide con tally?         │
│  Resultado: ✅ Total = 3                │
└─────────────────────────────────────────┘
```

---

### Ventajas de Pedersen Commitments

**1. Privacidad durante votación**
- Nadie sabe cómo votaste hasta el reveal
- Previene influencia o presión

**2. Integridad matemática**
- No puedes cambiar tu voto después del commitment
- La matemática lo impide

**3. Verificabilidad pública**
- Cualquiera puede verificar el conteo
- No necesitas confiar en nadie

**4. Eficiencia**
- Operaciones rápidas en curvas elípticas
- Costos de gas razonables en Soroban

---

## 010 - The Year of ZK 🚀

### Protocol 25: Nuevas Primitivas

Protocol 25 trae primitivas criptográficas indispensables para ZK avanzado:

#### 1. Poseidon Hash Function

**¿Qué es Poseidon?**
Una función hash diseñada específicamente para ZK circuits, mucho más eficiente que SHA-256 dentro de proofs.

**Por qué importa:**
- ✅ **ZK-friendly:** Requiere muchísimas menos operaciones en ZK
- ✅ **Rápida:** 10-100x más rápida que SHA en circuits
- ✅ **Segura:** Diseñada específicamente para resistir ataques

**Caso de uso:**
Merkle trees dentro de ZK proofs (esencial para rollups y privacy protocols)

---

#### 2. Poseidon2

**Evolución de Poseidon:**
Versión mejorada con mejor performance y seguridad.

**Mejoras:**
- Menos rondas (más rápido)
- Mayor seguridad contra ataques algebraicos
- Optimizada para hardware moderno

---

#### 3. BN-254 Curve

**¿Qué es BN-254?**
Otra curva elíptica pairing-friendly, complementaria a BLS12-381.

**Diferencias con BLS12-381:**
- **BN-254:** Más rápida, menos segura (100-bit security)
- **BLS12-381:** Más lenta, más segura (128-bit security)

**Cuándo usar cada una:**
- **BN-254:** Desarrollo, testing, aplicaciones de menor riesgo
- **BLS12-381:** Producción, high-value applications

---

### Enfoque en Privacy Tokens

**Objetivo de Protocol 25:**
Hacer posible los privacy tokens en Stellar.

**Privacy Tokens = Tokens completamente anónimos:**
- ❌ No se ve el balance
- ❌ No se ve quién envía
- ❌ No se ve quién recibe
- ✅ Solo se verifica que la transacción es válida

**Tecnologías necesarias:**
- ✅ Poseidon (para Merkle trees eficientes)
- ✅ BN-254/BLS12-381 (para ZK proofs)
- ✅ Verifiers (para validar proofs on-chain)

**Referencia:**
Ejemplo de implementación disponible:
https://github.com/jayz22/soroban-examples/tree/p25-preview/p25-preview

---

## 🔍 Ecosistema de Verifiers

### ¿Qué es un Verifier?

**Definición:**
Un verifier es un smart contract que puede verificar que una ZK proof es válida.

**Por qué son cruciales:**
Sin verifiers, no hay ZK. El verifier es el componente que hace posible confiar en computación off-chain.

---

### Verifiers Disponibles en Stellar

#### 1. Groth16

**Características:**
- Proofs más pequeñas (~200 bytes)
- Verificación rápida
- Requiere "trusted setup" (ceremonia)

**Ideal para:**
- Privacy tokens
- Votaciones
- Aplicaciones donde el tamaño de proof importa

**Trusted Setup:**
Es una ceremonia one-time donde múltiples participantes generan parámetros. Si al menos UNO es honesto, el sistema es seguro.

---

#### 2. Barretenberg (Ultrahonk)

**Características:**
- Sistema de proof más moderno
- NO requiere trusted setup
- Proofs más grandes pero más flexibles

**Desarrollado por:**
Aztec Network para su rollup privado

**Ideal para:**
- Aplicaciones que quieren evitar trusted setup
- Protocolos que necesitan actualizar circuits frecuentemente

---

### "What is ZK without verifiers!"

**La frase clave del workshop:**
No importa cuán sofisticado sea tu circuit ZK si no puedes verificarlo on-chain.

**Stellar ahora tiene:**
- ✅ Groth16 verifier
- ✅ Barretenberg (Ultrahonk)
- ✅ Soporte para agregar más verifiers

**Esto significa:**
Puedes usar ZK circuits creados con:
- Circom
- Noir
- Halo2
- Cairo
- Y muchos más

---

## 011 - DX is Key 🛠️

### Developer Experience es Fundamental

**Filosofía:**
La mejor tecnología es inútil si es difícil de usar. DX (Developer Experience) es tan importante como las features técnicas.

**Objetivo:**
Hacer que empezar con ZK en Stellar sea **ridículamente fácil**.

---

## 🚀 3 Herramientas para Quickstart

### 1. Stellar CLI

**¿Qué es?**
La herramienta oficial de línea de comandos para Stellar.

**Capacidades ZK:**
```bash
# Deploy un contrato con verifier
stellar contract deploy --wasm verifier.wasm

# Invocar verificación de proof
stellar contract invoke --id CONTRACT_ID -- verify \
  --proof proof.bin \
  --public-inputs inputs.json
```

**Instalación:**
```bash
cargo install stellar-cli
```

**Documentación:**
https://developers.stellar.org/docs/tools/cli/install-cli

**Por qué usarlo:**
- ✅ Official tool
- ✅ Constantemente actualizada
- ✅ Integración perfecta con Soroban
- ✅ Scripts automáticos

---

### 2. OpenZeppelin Wizard

**¿Qué es?**
Generador interactivo de contratos inteligentes.

**Capacidades:**
- Selecciona primitivas ZK que necesitas
- Genera código Soroban listo para usar
- Best practices incluidas
- Audited patterns

**Acceso:**
https://wizard.openzeppelin.com

**Ejemplo de uso:**
```
1. Selecciona "ZK Verifier"
2. Elige Groth16 o Ultrahonk
3. Configura parámetros
4. Download código Rust
5. Deploy a Stellar
```

**Por qué usarlo:**
- ✅ No empiezas de cero
- ✅ Código auditado y seguro
- ✅ Best practices automáticas
- ✅ Documentación integrada

---

### 3. Scaffold Stellar

**¿Qué es?**
Framework completo para desarrollar dApps en Stellar con stack moderno.

**Stack incluido:**
- **Frontend:** React + TypeScript
- **Backend:** Soroban contracts
- **Tooling:** Testing, deployment, UI components
- **Examples:** Incluye ejemplos de ZK

**Website:**
https://scaffoldstellar.org

**Características:**
```
├── contracts/          # Soroban smart contracts
├── frontend/          # React app
├── scripts/           # Deploy & testing
└── examples/
    └── zk-verifier/   # ZK implementation example
```

**Comandos rápidos:**
```bash
# Crear nuevo proyecto
npx create-scaffold-stellar my-zk-app

# Incluir ZK template
npx create-scaffold-stellar my-zk-app --template zk-verifier

# Desarrollo local
npm run dev

# Deploy a testnet
npm run deploy:testnet
```

**Por qué usarlo:**
- ✅ Full-stack en minutos
- ✅ Hot reload para desarrollo
- ✅ UI components pre-built
- ✅ Testing integrado
- ✅ Ejemplos funcionales

---

## 🎯 Workflow Recomendado

### Para Empezar Rápido (< 1 hora)

**Paso 1: Scaffold (5 min)**
```bash
npx create-scaffold-stellar my-first-zk --template zk-verifier
cd my-first-zk
npm install
```

**Paso 2: Explorar ejemplo (10 min)**
- Revisa `contracts/verifier.rs`
- Entiende el flujo de verificación
- Mira los tests en `tests/`

**Paso 3: Modificar (20 min)**
- Cambia el circuit por tu propio caso de uso
- Usa OpenZeppelin para generar boilerplate
- Ajusta public inputs

**Paso 4: Test local (10 min)**
```bash
npm test
```

**Paso 5: Deploy testnet (10 min)**
```bash
npm run deploy:testnet
```

**Paso 6: Interactuar (5 min)**
```bash
stellar contract invoke --id YOUR_CONTRACT -- verify \
  --proof your_proof.bin
```

**Total: ~60 minutos de zero a deployed ZK verifier** ✅

---

## 100 - Let's ZK on Stellar 🎉

### Qué Puedes Construir Ahora

Con las herramientas y primitivas disponibles, estos son proyectos alcanzables:

#### 1. Privacy Token (Básico)

**Concepto:**
Token ERC-20 style pero con balances privados.

**Stack:**
- Poseidon para Merkle tree
- Groth16 para proofs
- Pedersen commitments para balances

**Dificultad:** ⭐⭐⭐ (Intermedio)

**Tiempo estimado:** 2-3 días

---

#### 2. Anonymous Voting System

**Concepto:**
Sistema de votación donde:
- Los votos son privados
- El conteo es público y verificable
- Una persona = un voto (sin double-voting)

**Stack:**
- Pedersen commitments (visto en el workshop)
- Nullifiers para prevenir double-voting
- Groth16 verifier

**Dificultad:** ⭐⭐ (Principiante-Intermedio)

**Tiempo estimado:** 1-2 días

---

#### 3. Private Auction

**Concepto:**
Subasta donde las ofertas son privadas hasta el cierre.

**Stack:**
- Commitments para ofertas ocultas
- Reveal phase con ZK proof
- Time-locks en Soroban

**Dificultad:** ⭐⭐⭐ (Intermedio)

**Tiempo estimado:** 3-4 días

---

#### 4. ZK Identity (¡Tu Proyecto!)

**Concepto:**
Probar atributos de identidad sin revelar datos.

**Stack:**
- Poseidon para hashing de datos
- Groth16 para age proofs, nationality proofs
- BLS12-381 para signatures

**Dificultad:** ⭐⭐⭐⭐ (Avanzado)

**Tiempo estimado:** 1-2 semanas

**Nota:** ¡Esto es exactamente lo que construyeron en Spectra! 🎉

---

## 📚 Recursos Adicionales

### Documentación Oficial

**Stellar Developers:**
- https://developers.stellar.org
- Guías de Soroban
- API reference
- Ejemplos de código

**Soroban ZK Examples:**
- https://github.com/stellar/soroban-examples
- Protocol 25 preview branch
- Implementaciones de referencia

---

### Comunidades

**Discord:**
- Stellar Developers Discord
- Canales específicos de ZK y Soroban

**Twitter/X:**
- @StellarOrg
- @StellarDevs
- Sigue a Tupui: @PamphileRoy

**GitHub:**
- Contribuye a soroban-examples
- Reporta issues
- Comparte tus proyectos

---

### Learning Path Sugerido

**Nivel 1: Fundamentos (1 semana)**
1. Aprende Rust básico
2. Tutorial de Soroban
3. Deploy tu primer contrato
4. Entiende curvas elípticas básicas

**Nivel 2: ZK Basics (2 semanas)**
1. Estudia Pedersen commitments (visto en workshop)
2. Implementa votación simple
3. Entiende Groth16 a alto nivel
4. Usa Stellar CLI proficiently

**Nivel 3: ZK Intermediate (1 mes)**
1. Escribe tu primer circuit en Circom/Noir
2. Integra verifier en Soroban
3. Construye privacy token básico
4. Deploy a testnet

**Nivel 4: ZK Advanced (2-3 meses)**
1. Diseña circuits complejos
2. Optimiza gas costs
3. Implementa protocolos completos
4. Audita seguridad

---

## 🔑 Key Takeaways

### 1. ZK en Stellar es Accesible HOY
No es futuro, no es experimental. Protocol 22 y 25 trajeron todo lo necesario para construir.

### 2. Developer Experience es Prioridad
Stellar CLI, OpenZeppelin Wizard, Scaffold Stellar hacen que empezar sea trivial.

### 3. Las Primitivas Son Poderosas
BLS12-381, Poseidon, Groth16, Ultrahonk - tienes el arsenal completo.

### 4. Pedersen Commitments Son el Building Block
Entiende esto y entiendes el 80% de ZK applications.

### 5. Privacy ≠ Complexity
Construir aplicaciones privadas ya no requiere un PhD en criptografía.

### 6. El Ecosistema Está Creciendo
Más verifiers, más herramientas, más ejemplos. Ahora es el momento de construir.

### 7. "Get Dangerous" Realmente Significa Algo
Con estas herramientas, puedes construir ZK apps en producción en días, no meses.

---

## 💻 Código del Workshop

### Repositorio de Ejemplos

Todo el código mostrado en el workshop está disponible:

```bash
git clone https://github.com/stellar/soroban-examples
cd soroban-examples
git checkout p25-preview
cd p25-preview/zk-voting
```

**Contiene:**
- Implementación completa de Pedersen voting
- Tests comprehensivos
- Scripts de deployment
- Documentación detallada

---

## 🎓 Próximos Pasos Después del Workshop

### Inmediato (Hoy)
1. ✅ Clona el repositorio de ejemplos
2. ✅ Corre los tests localmente
3. ✅ Modifica el ejemplo de votación
4. ✅ Deploy a testnet

### Esta Semana
1. 🎯 Elige un proyecto ZK para construir
2. 🎯 Usa Scaffold Stellar para setup
3. 🎯 Implementa una feature básica
4. 🎯 Comparte en Discord

### Este Mes
1. 🚀 Completa tu primer ZK project
2. 🚀 Deploy a mainnet (si aplica)
3. 🚀 Escribe un tutorial
4. 🚀 Contribuye al repo de Stellar

---

## 🌟 Conclusión

### El Mensaje Final

**"Get dangerous under an hour"** no es solo un eslogan, es una promesa cumplida.

**Stellar + ZK = Superpoderes:**
- ✅ Privacy nativa
- ✅ Verificabilidad matemática
- ✅ Developer experience excelente
- ✅ Ecosistema en crecimiento
- ✅ Producción-ready hoy

**Tu Turno:**
Las herramientas están listas. Los ejemplos están funcionando. La comunidad está esperando.

**¿Qué vas a construir?** 🚀

---

## 🙏 Agradecimientos

**Workshop presentado por:**
- **Pamphile "Tupui" Roy** - Principal Engineer @ The Aha Company
  - Twitter: @PamphileRoy
  - Website: http://theaha.co

**Recursos clave:**
- Stellar CLI team
- OpenZeppelin
- Scaffold Stellar community
- Protocol 25 contributors

**Evento:**
Stellar Week 2024 - DevConnect Buenos Aires

---

## 📝 Notas Finales

Este workshop demostró que ZK en Stellar no es solo teoría:

✅ **Código real** - Todo funciona hoy
✅ **Herramientas reales** - CLI, wizards, scaffolds
✅ **Ejemplos reales** - Pedersen voting implementado
✅ **Producción real** - Deploy a mainnet posible

**El futuro de blockchain privado y verificable está aquí, en Stellar.**

**¡Hora de construir!** ⚡

---

**Stellar Week 2024** | Workshop by Tupui Roy

*"Welcome ZK. The year of ZK. DX is key. Let's ZK on Stellar."* 🌟