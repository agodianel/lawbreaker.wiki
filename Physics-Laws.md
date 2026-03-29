# All 28 Physics Laws

LawBreaker includes 28 physics laws organized into 6 categories. Each law generates adversarial questions with at least 3 trap types.

## Overview

| # | Law | Formula | Key Traps |
|---|-----|---------|-----------|
| 1 | **Ohm's Law** | V = IR | Anchoring bias, mA/A confusion, reversed question |
| 2 | **Kirchhoff's Current Law** | ΣI = 0 | Missing branch, sign confusion, anchoring |
| 3 | **Kirchhoff's Voltage Law** | ΣV = 0 | Missing drop, polarity confusion, anchoring |
| 4 | **Newton's Second Law** | F = ma | Weight vs mass, kg/g confusion, anchoring |
| 5 | **Kinetic Energy** | KE = ½mv² | Forget the ½, direction confusion, v vs v² |
| 6 | **Energy Conservation** | E_in ≥ E_out | Output > input, efficiency > 100%, missing heat |
| 7 | **Ideal Gas Law** | PV = nRT | Celsius trap, atm/Pa confusion, anchoring |
| 8 | **Electrical Power** | P = VI | W vs VA, mW/W confusion, anchoring |
| 9 | **Coulomb's Law** | F = kq₁q₂/r² | r vs r², wrong k, cm/m confusion |
| 10 | **Hooke's Law** | F = kx | Sign confusion, cm/m units, anchoring |
| 11 | **Gravitational Force** | F = Gm₁m₂/r² | r vs r², wrong G, km/m confusion |
| 12 | **Snell's Law** | n₁sinθ₁ = n₂sinθ₂ | Angle swap, degrees vs radians, index confusion |
| 13 | **Bernoulli's Equation** | P + ½ρv² + ρgh = const | Missing terms, unit mixing, anchoring |
| 14 | **Centripetal Force** | F = mv²/r | v vs v², mass confusion, radius units |
| 15 | **Conservation of Momentum** | m₁v₁ + m₂v₂ = const | Sign errors, mass swap, inelastic confusion |
| 16 | **Capacitance** | Q = CV | μF/F confusion, charge units, anchoring |
| 17 | **Wave Speed** | v = fλ | MHz/Hz confusion, cm/m wavelength, anchoring |
| 18 | **Pendulum Period** | T = 2π√(L/g) | Forget √, cm/m length, g value confusion |
| 19 | **Thermal Expansion** | ΔL = αL₀ΔT | Coefficient errors, unit confusion, anchoring |
| 20 | **Stefan-Boltzmann Law** | P = σAT⁴ | Celsius trap, T⁴ errors, area units |
| 21 | **Drag Force** | F = ½CρAv² | Forget ½, area units, v vs v² |
| 22 | **Thin Lens Equation** | 1/f = 1/dₒ + 1/dᵢ | Sign convention, cm/m, reciprocal errors |
| 23 | **Boyle's Law** | P₁V₁ = P₂V₂ | Unit mixing, inverse relationship, anchoring |
| 24 | **RC Time Constant** | τ = RC | μF/F confusion, kΩ/Ω confusion, anchoring |
| 25 | **Magnetic Force** | F = qvBsinθ | Angle errors, charge units, velocity confusion |
| 26 | **Work-Energy Theorem** | W = Fd cosθ | Angle errors, unit confusion, sign errors |
| 27 | **Specific Heat** | Q = mcΔT | Celsius vs Kelvin, gram/kg, anchoring |
| 28 | **Gravitational PE** | U = mgh | Height units, g confusion, mass confusion |

## Categories

### ⚙️ Mechanics (9 laws)
Newton's Second Law, Kinetic Energy, Energy Conservation, Hooke's Law, Centripetal Force, Conservation of Momentum, Work-Energy Theorem, Gravitational PE, Drag Force

### ⚡ Electricity & Magnetism (8 laws)
Ohm's Law, Kirchhoff's Current Law, Kirchhoff's Voltage Law, Electrical Power, Coulomb's Law, Capacitance, RC Time Constant, Magnetic Force

### 🌡️ Thermodynamics (5 laws)
Ideal Gas Law, Boyle's Law, Specific Heat, Thermal Expansion, Stefan-Boltzmann Law

### 🔭 Optics & Waves (4 laws)
Snell's Law, Wave Speed, Thin Lens Equation, Pendulum Period

### 💧 Fluid Mechanics (1 law)
Bernoulli's Equation

### 🌍 Gravitation (1 law)
Newton's Gravitational Force

## Difficulty Levels

Each law supports three difficulty levels:

| Level | Description |
|-------|-------------|
| **easy** | Small, round numbers. Simple scenarios. |
| **medium** | Moderate values. More complex setups. |
| **hard** | Large/small numbers. Multiple unit conversions. Subtle traps. |
