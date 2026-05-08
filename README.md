# kappa-combustion

Bibliothèque Python de calculs de combustion — Kappa Dubois.

Stœchiométrie, composition des fumées, température adiabatique, enthalpie et débits pour les gaz combustibles industriels.

## Installation

```
pip install git+https://github.com/duboyfoot/kappa-combustion.git
```

Ou en mode développement depuis les sources :

```
pip install -e .
```

## Exemple d'utilisation

```python
import combustion

# --- Combustibles disponibles ---
print(combustion.fuel_names())
# ['Gaz_naturel', 'Methane', 'Propane', 'BFG_Sidmar', ...]

# --- Stœchiométrie ---
fuel = "Gaz_naturel"
va = combustion.stoich_air_vol(fuel)
print(f"Va = {va:.2f} Nm³_air/Nm³_fuel")      # Va = 9.96 Nm³_air/Nm³_fuel

# --- PCI ---
pci = combustion.lhv_vol(fuel)
print(f"PCI = {pci/1e6:.2f} MJ/Nm³")           # PCI = 37.18 MJ/Nm³

# --- Débits à partir de la puissance ---
flows = combustion.flow_fuel(power_W=10e6, fuel=fuel, air_fuel_ratio=1.1)
print(f"Gaz    = {flows['fuel_Nm3h']:.1f} Nm³/h")   # 968.2 Nm³/h
print(f"Air    = {flows['air_Nm3h']:.0f} Nm³/h")    # 10612 Nm³/h
print(f"Fumées = {flows['flue_kgs']:.2f} kg/s")     # 4.01 kg/s

# --- Composition des fumées ---
compo = combustion.waste_gas_composition(fuel, air_fuel_ratio=1.1)
print(f"CO2={compo['CO2']:.1f}%  H2O={compo['H2O']:.1f}%  O2={compo['O2']:.1f}%")

# --- Température adiabatique ---
Tad = combustion.adiabatic_temperature(fuel, air_fuel_ratio=1.1)
print(f"T adiabatique = {Tad - 273:.0f} °C")    # 1952 °C

# --- Enthalpie des fumées ---
flue_c = combustion.flue_gas_composition(fuel, air_fuel_ratio=1.1)
h = combustion.mixture_enthalpy_vol(flue_c, T_K=1200 + 273)
print(f"H fumées à 1200°C = {h/1e6:.3f} MJ/Nm³")

# --- Indice de Wobbe ---
w = combustion.wobbe_index(fuel)
print(f"Wobbe = {w/1e6:.2f} MJ/Nm³")            # 47.34 MJ/Nm³
```

## Modules

| Module | Contenu |
|--------|---------|
| `combustion.core` | Stœchiométrie, volume fumées, composition fumées, débits, T adiabatique |
| `combustion.thermo` | Cp, enthalpie, densité des mélanges gazeux, PCI, échangeur |
| `combustion.database` | Combustibles, comburants, propriétés des gaz élémentaires |
| `combustion.math_utils` | Bisection, interpolation, polynômes Cp |

## API principale

| Fonction | Description |
|----------|-------------|
| `stoich_air_vol(fuel)` | Volume d'air stœchiométrique [Nm³_air/Nm³_fuel] |
| `stoich_air_kg(fuel)` | Air stœchiométrique [kg_air/kg_fuel] |
| `flue_gas_volume_wet(fuel, air, e)` | Volume de fumées humides [Nm³_fumées/Nm³_fuel] |
| `flue_gas_composition(fuel, air, e)` | Composition fumées combustion complète [%] |
| `waste_gas_composition(fuel, air, e)` | Composition fumées avec équilibre eau-gaz [%] |
| `flow_fuel(power_W, fuel, air, e)` | Débits gaz, air, fumées depuis la puissance |
| `adiabatic_temperature(fuel, air, e)` | Température de flamme adiabatique [K] |
| `lhv_vol(fuel)` | PCI volumique [J/Nm³] |
| `lhv_kg(fuel)` | PCI massique [J/kg] |
| `wobbe_index(fuel)` | Indice de Wobbe [J/Nm³] |
| `mixture_enthalpy_vol(compo, T_K)` | Enthalpie volumique d'un mélange [J/Nm³] |
| `temperature_from_enthalpy(compo, h)` | Température depuis l'enthalpie [K] |
| `heat_exchanger(...)` | Températures de sortie d'un échangeur |

## Données incluses

- **basdo_gaz.csv** : propriétés de 30+ gaz élémentaires (Cp(T), PCI, masse molaire)
- **Fuels.csv** : compositions de 25 combustibles industriels (gaz naturel, BFG, COG, propane…)
- **Comburants.csv** : compositions air sec, air enrichi O2

## Projet associé

Ce package est utilisé par le calculateur thermique **VRTF** (four à tubes radiants verticaux) :
[github.com/duboyfoot/vrtf](https://github.com/duboyfoot/vrtf)

## Prérequis

Python ≥ 3.11, aucune dépendance externe.
