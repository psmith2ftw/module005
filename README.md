# Module 6: Reaction Selectivity Optimization
## Competing Reactions and Temperature-Dependent Kinetics

---

## Overview

In this module, you'll analyze how **temperature affects reaction selectivity** in competing parallel reactions for industrial toluene nitration. Building on your aspirin synthesis experience with selectivity, you'll discover why chemical engineers must balance **reaction speed** (fast production) with **product selectivity** (making the right product) when designing reactors for valuable chemical intermediates.

**Key challenge:** This is a **computational assignment** that uses analytical kinetic equations and spreadsheet analysis to optimize industrial processes. While calculating selectivity across 20+ temperatures and 100+ time points by hand would be tedious, the pseudo-first-order simplification means you can use straightforward exponential equations in Excel rather than complex programming.

---

## Learning Objectives

By completing this module, you will:

1. **Understand parallel reaction kinetics** and competitive pathways
2. **Apply Arrhenius equation** to predict temperature-dependent rate constants
3. **Analyze selectivity trade-offs** between desired and undesired products
4. **Use analytical solutions** (Excel + mathematics) to solve kinetic problems
5. **Optimize reaction conditions** for maximum economic value
6. **Create engineering visualizations** (contour plots, 3D surfaces) for process optimization
7. **Make data-driven recommendations** for industrial reactor design

---

## The Problem: Toluene Nitration

### The Reactions

When toluene reacts with nitric acid, it can form two different products:

```
Toluene + HNO₃ → ortho-Nitrotoluene (desired)     [k₁, Ea₁ = 45000 J/mol]
Toluene + HNO₃ → para-Nitrotoluene (undesired)    [k₂, Ea₂ = 52000 J/mol]
```

### Why This Matters

**ortho-Nitrotoluene:**
- **Value:** $18,500/tonne  
- **Uses:** Critical pharmaceutical intermediates (saccharin, analgesics), high-performance dyes  
- **Market:** High-value specialty chemical with strong demand

**para-Nitrotoluene:**
- **Value:** $2,400/tonne      
- **Uses:** Industrial solvents, low-grade chemical intermediates  
- **Market:** Commodity chemical with thin margins  

**meta-Nitrotoluene (side reaction):**
- **Value:** $1,800/tonne  
- **Issue:** Thermodynamically most stable, but kinetically unfavored at moderate temperatures  
- **Problem:** Can become dominant pathway at very high temperatures

**Trinitrotoluene (TNT) - Safety Concern:**  
- **Formation:** Occurs if reaction is driven too hard (high temperature + long residence time)  
- **Hazard:** Highly explosive - major safety risk in industrial operations  
- **Prevention:** Critical to maintain controlled temperature and residence time limits  

### The Challenge

- **At low temperature (300 K):**
  - High selectivity for valuable ortho-product  ✓
  - But reaction rates are extremely slow (takes hours) ✗
  
- **At moderate temperature (380 K):**
  - Good balance of rate and selectivity ?
  - But meta-product begins to compete ✗
  
- **At high temperature (450 K):**
  - Much faster reaction rates (orders of magnitude) ✓  
  - But poor selectivity for ortho-product  ✗
  - **Safety risk:** Potential TNT formation at extreme conditions ⚠️

**Industrial Reality:** Nitration plants have exploded due to runaway reactions. Temperature and residence time control are critical for both economics and safety.

### Your Mission

Find the optimal operating conditions where:  
1. **Production rate** is fast enough to be economical    
2. **Selectivity** favors the valuable ortho-product over para-product  
3. **Safety margins** prevent TNT formation and runaway reactions  
4. **Total profit** is maximized (accounting for both production rate and product value)  
5. Understand how this connects to your aspirin synthesis selectivity experience  

**Note:** This assignment focuses on the two main competing pathways (ortho vs. para). The meta-pathway and TNT formation represent advanced considerations that real plants must monitor but are beyond our current scope.

---

## Conceptual Foundation: Why Activation Energy Controls Selectivity

### Molecular-Level Understanding

In your aspirin synthesis, you saw how different reaction pathways compete. The same principle applies here, but now we can **quantify** the competition using kinetics.

**Key insight:** Different activation energies mean different temperature sensitivities!


$k\; =\; Ae^{\frac{-Ea}{RT}}$


**Because Ea₁ < Ea₂:**  
- **ortho-pathway** (Ea₁ = 45000 J/mol): Less sensitive to temperature  
- **para-pathway** (Ea₂ = 52000 J/mol): More sensitive to temperature

**Result:** As temperature increases, the para-pathway "catches up" and selectivity decreases.


**Engineering trade-off:** Speed vs. selectivity!

---

## Engineering Approach: Arrhenius Kinetics

### The Arrhenius Equation

For each reaction pathway:
$k\; =\; Ae^{\frac{-Ea}{RT}}$

Where:
- **A** = pre-exponential factor (collision frequency)
- **Ea** = activation energy (energy barrier height)  
- **R** = gas constant = 8.314 J/(mol·K)
- **T** = temperature (K)

### Rate Laws for Parallel Reactions

**Reaction rates:**
```
r₁ = k₁[Toluene][HNO₃]    (ortho-nitrotoluene formation)
r₂ = k₂[Toluene][HNO₃]    (para-nitrotoluene formation)  
```

**Mass balances:**
```
d[Toluene]/dt = -r₁ - r₂ = -(k₁ + k₂)[Toluene][HNO₃]
d[ortho]/dt = r₁ = k₁[Toluene][HNO₃]  
d[para]/dt = r₂ = k₂[Toluene][HNO₃]
```

**Selectivity definition:**
```
S = [ortho]/[para] = k₁/k₂
```

### Why Use Computational Tools?

These **coupled differential equations** require numerical integration. While solvable analytically for simple cases, industrial systems often involve:
- Multiple competing reactions (>2 pathways)
- Temperature-dependent properties  
- Complex reactor configurations
- Non-constant concentrations

**Engineering approach:** Use analytical solutions when possible (like our pseudo-first-order case), then focus on **optimization and analysis**. While complex industrial systems might require numerical methods, this assignment shows you can often simplify the mathematics to get direct analytical expressions!

---

## Computational Methodology

### Excel-Based Analysis (Recommended Approach)

**What you receive:**
- **Parameter packet:** Your unique Arrhenius parameters (A₁, A₂, Ea₁, Ea₂ in J/mol)
- **This README:** Complete instructions and Excel formulas  
- **Plotting tool access:** Web-based tool for creating professional visualizations

**Analysis workflow:**
1. **Set up Excel calculations** using the analytical formulas provided below
2. **Generate your dataset** across temperature and time ranges
3. **Create basic plots** in Excel (Arrhenius plots, concentration vs time)
4. **Use plotting tool** to create contour plots and 3D surfaces by pasting your data
5. **Perform optimization analysis** to find optimal operating conditions

### Provided Plotting Tool

You have access to a web-based plotting tool where you can:
- **Paste spreadsheet data** directly from Excel
- **Create contour plots** showing selectivity, conversion, or profit vs temperature and time
- **Generate 3D surface plots** for process visualization
- **Add custom labels** and adjust projection angles
- **Save high-quality images** for your report

**Supported plot types:**
- 2D contour plots with constraint overlays
- 3D surface plots with multiple variables
- Combined optimization surfaces
- Professional formatting with custom color schemes

Students are encouraged to explore different visualization approaches using this tool to best communicate their optimization results.

### Pseudo-First-Order Kinetics Simplification

**The mathematical approach:** Since HNO₃ is in massive excess (10.0 M vs. 2.0 M toluene), we can use **pseudo-first-order kinetics**:

```
Original: r₁ = k₁[Toluene][HNO₃]
Simplified: r₁ = k₁'[Toluene] where k₁' = k₁ × [HNO₃]
```

**Why this works:** When [HNO₃] >> [Toluene], the HNO₃ concentration stays essentially constant throughout the reaction, so we can absorb it into the rate constant.

### Analytical Solutions (No Numerical Integration Needed!)

**For pseudo-first-order parallel reactions:**
```
k₁' = k₁ × [HNO₃]    (pseudo-first-order rate constant for ortho)
k₂' = k₂ × [HNO₃]    (pseudo-first-order rate constant for para)  
k_total = k₁' + k₂'   (total consumption rate)
```

**Concentration vs. time (analytical solutions):**
```
[Toluene](t) = [Toluene]₀ × exp(-k_total × t)
[ortho](t) = [Toluene]₀ × (k₁'/k_total) × (1 - exp(-k_total × t))
[para](t) = [Toluene]₀ × (k₂'/k_total) × (1 - exp(-k_total × t))
```

**Selectivity:**
```
S = [ortho]/[para] = k₁'/k₂' = k₁/k₂    (constant throughout reaction!)
```

**Key insight:** You can implement this directly in Excel using simple exponential functions - no complex programming needed!

## Student Materials

**What you receive:**
- **Parameter packet:** Your unique Arrhenius parameters (A₁, A₂, Ea₁, Ea₂)
- **This README:** Complete instructions for analysis and calculations
- **Plotting tool access:** Web-based tool for creating 3D surfaces and contour plots


**Analysis approach:** Use Excel, Google Sheets, or a similar Spreadsheet setup for calculations and the provided plotting tool for visualization. You can paste your spreadsheet data into the plotting tool, adjust labels and projection, then save your 3D or contour plots as images for your report.

**Step 1: Selectivity vs. Temperature**
- Create column for temperatures: 300, 310, 320, ..., 500 K
- Calculate k₁(T) = A₁ × EXP(-Ea₁/(8.314×T))
- Calculate k₂(T) = A₂ × EXP(-Ea₂/(8.314×T)) 
- Calculate selectivity = k₁/k₂

**Step 2: Concentration vs. Time**
- For each temperature, create time column: 0, 10, 20, 30 . . . 180min
- Calculate k₁' = k₁ × [HNO₃], k₂' = k₂ × [HNO₃], k_total = k₁' + k₂'
- [Toluene] = 2.0 × EXP(-k_total × time)
- [ortho] = 2.0 × (k₁'/k_total) × (1 - EXP(-k_total × time))
- [para] = 2.0 × (k₂'/k_total) × (1 - EXP(-k_total × time))


### Your Analysis Tasks

**1. Data Import and Processing**
- Calculate key metrics: conversion, selectivity, production rates
- Identify trends and optimal operating windows

**2. Optimization Analysis**  
- Create contour or surface plots for Selectivity vs. (Temperature, Time) and Profit vs. (Temperature, Time)
- Find conditions that maximize profit function

**3. Economic Analysis**

**Product Values:**
- **ortho-Nitrotoluene:** $18,500/tonne (high-value pharmaceutical intermediate)
- **para-Nitrotoluene:** $2,400/tonne (commodity chemical)

**Operating Cost Function:**

Operating costs:
- \$200 per hour fixed
- \$50 per hour for every 10 degree increment above 300K


**Profit Calculation:**
```
Revenue = (ortho produced × $18,500) + (para produced × $2,400)  
Profit  = Revenue - Operating Cost
```

**Examples:**
- At 300K: Operating cost = $200/hour
- At 350K: Operating cost = $200 + 50×(50/10) = $450/hour  
- At 400K: Operating cost = $200 + 50×(100/10) = $700/hour

**Note:** The dramatic value difference ($18,500 vs $2,400) means that even small improvements in selectivity can have massive economic impact. A 10% shift from para to ortho production can increase revenue by >50%!

---

## What You'll Calculate

### Part 1: Arrhenius Analysis (Excel or Calculator)

**Given data for your unique system:**
- A₁ = ~5 × 10⁴ L/(mol·min)
- A₂ = ~4 × 10⁴ L/(mol·min)  
- Ea₁ = ~45 kJ/mol
- Ea₂ = ~52 kJ/mol

**Calculate:**
1. **Rate constants** k₁(T) and k₂(T) for 300-500 K (10 K steps, 21 total temperatures)
2. **Selectivity ratio** S(T) = k₁(T)/k₂(T) vs. temperature  
3. **[Optional] Arrhenius plots:** ln(k₁) and ln(k₂) vs. 1000/T to validate linear behavior

### Part 2: Kinetic Modeling (Analytical Solutions)

**Using pseudo-first-order kinetics:**
- **HNO₃ concentration:** 10.0 M (massive excess)
- **Temperature range:** 300-500 K (21 temperatures)
- **Time range:** 0-180 minutes in 10min increments (or smaller)
- **Initial conditions:** [Toluene]₀ = 2.0 M

**For each temperature, calculate using analytical formulas:**
- **Pseudo-first-order constants:** k₁' = k₁ × 10.0, k₂' = k₂ × 10.0
- **Concentration profiles:** 
  - $[Toluene](t)$ = 2.0 × exp(-(k₁' + k₂') × t)  
  - $[ortho](t)$ = 2.0 × (k₁'/(k₁'+k₂')) × (1 - exp(-(k₁'+k₂') × t))
  - $[para](t)$ = 2.0 × (k₂'/(k₁'+k₂')) × (1 - exp(-(k₁'+k₂') × t))
- **Conversion:** X(t) = $([Toluene]₀ - [Toluene](t))/[Toluene]₀$
- **Selectivity:** S = 
- 
### Part 3: Optimization Analysis

**Create visualizations:**
1. **Contour/Surface Plot:** Selectivity vs. (Temperature, Time)
2. **Contour/Surface Plot:** Conversion vs. (Temperature, Time) 
3. **Contour/Surface Plot:** Profit vs. (Temperature, Time)


### Part 4: Process Design Recommendations

**Based on your optimization:**
1. **Recommended operating conditions:** T_opt, t_residence (time)
2. **Expected performance:** Conversion, selectivity, production rates
3. **Sensitivity analysis:** How much does profit change if T ± 10 K?
4. Note any safety concerns or side product issues.
---

## Excel Implementation Guide (Recommended)

### Setting Up Your Spreadsheet

**Column Structure for Selectivity Analysis:**
- Keep Temperature as a single column, changes by row
- Keep Time as a single row, changes by column
- Likely 5 blocks/grids of Temp vs Time (Toluene, Ortho, Para, Selecivity, Profit)

Initially, get rate constant values as a function of temperature in the first part of your sheet, then use these values for the time series calculations for each block/grid.


### Quality Control Checks

**Mass Balance Verification:**
- Check: [Toluene] + [ortho] + [para] ≈ 2.0 M (should be within 0.01%)
- Formula: =E2+F2+G2 should equal 2.0

**Arrhenius Linearity:**
- Plot ln(k) vs. 1000/T - should be linear with R² > 0.99
- Use Excel's LINEST function to check linearity




---

## Common Mistakes to Avoid

### 1. Unit Consistency (CRITICAL!)

❌ **Wrong:** Mixing activation energies in kJ/mol with R in J/(mol·K)
```
k = A × exp(-Ea/RT)  
k = 2.4e8 × exp(-45/8.314/300)  ← Wrong units!
```

✓ **Right:** Convert to consistent units
```
k = 2.4e8 × exp(-45000/(8.314×300))  ← Ea in J/mol
```

### 2. Selectivity Calculation Errors

❌ **Wrong:** Selectivity = k₁ - k₂
❌ **Wrong:** Selectivity = [ortho] - [para]

✓ **Right:** Selectivity = [ortho]/[para] = k₁/k₂

### 3. Time-Dependent Selectivity Confusion

❌ **Wrong:** Assuming selectivity is constant with time

✓ **Right:** Selectivity = [ortho]/[para] changes as reaction proceeds
- **Initial selectivity** ≈ k₁/k₂ (kinetic control)
- **Later selectivity** affected by depletion effects

### 4. Temperature Range Errors

❌ **Wrong:** Using Celsius in Arrhenius equation
```
k = A × exp(-Ea/R×25)  ← 25°C, wrong!
```

✓ **Right:** Always use Kelvin
```
k = A × exp(-Ea/R×298)  ← 298 K, correct!
```

❌ **Wrong:** Ignoring conservation of mass

✓ **Right:** Always check: [Toluene]₀ = [Toluene] + [ortho] + [para]

---

## Visualization Best Practices

### Professional Plot Requirements

**Essential elements for all plots:**
- ✓ Clear axis labels with units
- ✓ Descriptive title explaining what's shown
- ✓ Legend for multiple data series
- ✓ Color scale bar for contour plots  
- ✓ Grid lines for easy reading
- ✓ Consistent font sizes (≥12 pt)

### Figure Captions

**Excellent caption example:**
> "**Figure 1.** Selectivity (ortho/para ratio) vs. temperature and reaction time for toluene nitration. Contour lines show constant selectivity values. The shaded region indicates conditions where selectivity >4.0 and conversion >60%, representing economically viable operating conditions. Optimal conditions occur at approximately 340 K and 45 minutes residence time."

**Poor caption example:**
> "Figure 1: Selectivity plot"

---

## Engineering Report Structure

### Executive Summary 
**Include:**
- **Objective:** Optimize toluene nitration for maximum profitability
- **Key findings:** Optimal temperature, time, expected performance
- **Recommendation:** Specific operating conditions with quantitative justification
- **Impact:** Projected profit improvement vs. current operations

### Technical Analysis 
**Section 1: Kinetic Parameter Analysis**
- Arrhenius plot validation (ln(k) vs. 1/T)  
- Temperature sensitivity quantification with visuals

**Section 2: Process Optimization**
- Constraint definition and justification
- Methodology explanation with appropriate reference to visuals

**Section 3: Economic Assessment**
- Profit function description
- Operating cost assumptions  
- Risk analysis under parameter uncertainty (i.e. what if the temp goes up or down by 10 degrees)?

### Supporting Evidence

**Required tables:**
1. Selectivity, profit, conversion at 300, 400, 500, and your maximun for your recommended time.


---


### Collaborative Learning (Encouraged)

**You MAY:**
- Discuss general kinetic concepts and Arrhenius equation
- Help debug Excel formulas and analytical calculations
- Explain optimization approaches and methodologies
- Share general plotting techniques and formatting tips
- Use AI for proofreading and conceptual explanations

### Individual Work (Required)

**You MAY NOT:**
- Share your specific parameter values or simulation results
- Copy someone else's plots, analysis, or calculations
- Submit identical optimization results or recommendations
- Share completed reports or substantial text passages

**Remember:** Each student receives unique kinetic parameters, so your results should be quantitatively different from classmates!

---

## Grading Breakdown

| Category | Points | What's Being Evaluated |
|----------|--------|------------------------|
| **Kinetic Analysis** | 30 | Arrhenius calculations, rate constants, analytical solutions |
| **Optimization** | 25 | Contour plots, constraint handling, optimal conditions |
| **Economic Assessment** | 20 | Profit calculations, sensitivity analysis, recommendations |
| **Visualizations** | 15 | Professional plots, clear figures, proper captions |
| **Report Quality** | 10 | Organization, clarity, engineering communication |
| **Total** | 100 | |

---


## Final Thoughts

This assignment bridges fundamental kinetics with real process optimization challenges. You're not just calculating rate constants—you're learning how chemical engineers make multimillion-dollar decisions about reactor design and operating conditions.

The toluene nitration you're optimizing represents a class of problems found throughout the chemical industry. The same analytical approach applies to pharmaceutical synthesis, polymer production, and specialty chemical manufacturing.

**Key takeaways:**
1. **Kinetics and economics are inseparable** in process design
2. **Computational tools enable complex optimization** that would be impossible manually
3. **Multiple constraints must be balanced** simultaneously
4. **Visualization is essential** for understanding optimization landscapes  
5. **Professional communication** transforms analysis into actionable recommendations

**Remember:** Industrial processes worth billions of dollars depend on exactly this type of analysis. Master these skills now, and you'll be ready to tackle real engineering challenges!

---

**Questions?** Review this README first, then ask in class or office hours. Don't wait until the last minute—start early and iterate!
