# Kinetics Parameters - Aguilera Palacios, Dana Isabella

## Your Assigned Parameters (Parameter Set 15)

**Pre-exponential Factors:**
- A₁ (ortho pathway): 6.69e+04 L/(mol·min)
- A₂ (para pathway): 4.98e+04 L/(mol·min)

**Activation Energies:**
- Ea₁ (ortho pathway): 45003 J/mol
- Ea₂ (para pathway): 50071 J/mol

**Reaction Conditions:**
- Initial toluene concentration: 2.0 mol/L
- HNO₃ concentration: 10.0 mol/L (excess)
- Temperature range for analysis: 300-500 K
- Time range for analysis: 0-180 minutes

## Instructions

All assignment instructions, Excel formulas, and analysis guidelines are provided in the main Module 6 README document.

**Product Economics:**

- ortho-Nitrotoluene: $18,500/tonne
- para-Nitrotoluene: $2,400/tonne
- Operating costs: $200/hour baseline + $50/hour per 10K above 300K

**Profit Function:**
```
Operating Cost ($/hour) = 200 + 50 × max(0, (T - 300)/10)
Revenue ($/hour) = (ortho production rate × $18,500) + (para production rate × $2,400)
Profit  = Revenue - Operating Cost
```

## Next Steps

1. Review the Module 6 README for complete instructions
2. Set up your Excel analysis using the provided formulas
3. Use the provided plotting tool for creating contour/surface plots
4. Complete your optimization analysis and report

Good luck!
