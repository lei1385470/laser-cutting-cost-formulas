# Laser Cutting & Engraving Cost Formulas (Open Reference)

Open mathematical formulas, sheet-nesting equations, and realistic machine hourly-rate benchmarks for CO2, diode, and MOPA fiber laser workshops (xTool, LightBurn, OMTech, Glowforge, Thunder).

**Free 100% Browser-Local SVG & DXF Calculator (Zero Uploads):**
- English Workbench: https://250047749.xyz/
- Deutsch / DACH Workbench (EUR, DIN A4 PDF, MwSt.): https://250047749.xyz/de/

## 1. True Machine Hourly Operating Rate

```text
Machine Rate ($/hr) = (Purchase Price / Useful Life Hours)
                    + (Tube or Diode Replacement Cost / Source Life Hours)
                    + (Power Draw kW * Electricity Rate $/kWh)
                    + Maintenance & Filter Reserve ($/hr)
```

## 2. Vector Path Cycle Time Formula

```text
Run Time (min/unit) = (
    (Cut Length mm * Passes / Cut Speed mm/s)
  + (Score Length mm / Score Speed mm/s)
  + (Engraved Fill Area mm² / (Engrave Speed mm/s * Line Interval mm))
) * Motion Overhead Factor / 60
```

## 3. Optimal 0° vs. 90° Sheet Nesting Yield

```text
Usable W = Sheet W - 2 * Edge Margin
Usable H = Sheet H - 2 * Edge Margin
Parts_0deg  = floor((Usable W + Spacing) / (Part W + Spacing)) * floor((Usable H + Spacing) / (Part H + Spacing))
Parts_90deg = floor((Usable W + Spacing) / (Part H + Spacing)) * floor((Usable H + Spacing) / (Part W + Spacing))
Parts per Sheet = max(Parts_0deg, Parts_90deg)
Landed Material Cost / Unit = (Sheet Cost / Parts per Sheet) * (1 + Scrap Buffer %)
```

## 4. Algebraic Marketplace & Etsy Fee Margin Solver (2026)

```text
Target Selling Price = (COGS + Fixed Platform Fee) / (1 - Platform Fee % - Target Net Margin %)
```
- Etsy Standard (US): `9.5%` (`6.5%` transaction + `3%` payments) + `$0.45` (`$0.20` listing + `$0.25` payment)
- Etsy + 12% Offsite Ads: `21.5%` + `$0.45`
- Etsy + 15% Offsite Ads: `24.5%` + `$0.45`

## Free Specialized Online Calculators (No Login, Local SVG/DXF Parser)

- [Laser Engraving Pricing Calculator](https://250047749.xyz/laser-engraving-pricing-calculator/)
- [SVG Path Length Calculator](https://250047749.xyz/svg-path-length-calculator/)
- [DXF Cut Length & Cost Estimator](https://250047749.xyz/dxf-cut-length-cost-estimator/)
- [LightBurn Job Cost Calculator (Alt+P)](https://250047749.xyz/lightburn-job-cost-calculator/)
- [xTool Pricing Calculator (P2, S1, F1, D1 Pro)](https://250047749.xyz/xtool-pricing-calculator/)
- [Glowforge Pricing Calculator](https://250047749.xyz/glowforge-pricing-calculator/)
- [OMTech CO2 Laser Cost Calculator](https://250047749.xyz/omtech-co2-laser-cost-calculator/)
- [Etsy Laser Cut Profit Calculator](https://250047749.xyz/etsy-laser-cut-profit-calculator/)
- [Laser Engraved Tumbler Pricing Calculator](https://250047749.xyz/laser-engraved-tumbler-pricing-calculator/)
- [Fiber Laser Metal Engraving Cost Calculator](https://250047749.xyz/fiber-laser-metal-engraving-cost-calculator/)

## Deutsch / DACH: Laserschneiden & Lasergravur Kosten berechnen

Kostenlose browserbasierte Kalkulatoren für Laser-Workshops im DACH-Raum (EUR, DIN A4 PDF-Angebot, MwSt. & 0°/90°-Verschnittoptimierung, 100 % lokal ohne Datei-Upload):

- [Laserschneiden Kosten berechnen (SVG/DXF & 0°/90° Nesting)](https://250047749.xyz/de/laser-cutting-cost-calculator/)
- [xTool Preisrechner (P2, S1, F1 Ultra, F1 & D1 Pro)](https://250047749.xyz/de/xtool-pricing-calculator/)
- [Lasergravur Kosten berechnen (EUR & MwSt.)](https://250047749.xyz/de/laser-engraving-pricing-calculator/)
- [LightBurn Alt+P Kostenrechner](https://250047749.xyz/de/lightburn-job-cost-calculator/)
- [DXF-Schnittlänge & CAD-Kostenrechner](https://250047749.xyz/de/dxf-cut-length-cost-estimator/)

## Free CC0 3mm Laser Kerf Test Gauge SVG (xTool / LightBurn / Glowforge)

- **Direct Repo SVG File:** [downloads/kerfquote-3mm-kerf-test-gauge.svg](downloads/kerfquote-3mm-kerf-test-gauge.svg) (CC0 100×55 mm vector gauge with 2.70–3.00 mm slots, 10 mm square/circle check, and 50 mm score scale)
- **Interactive Download & Guide (EN):** https://250047749.xyz/free-laser-kerf-test-svg/
- **Interaktive Vorlage & Anleitung (DE):** https://250047749.xyz/de/free-laser-kerf-test-svg/
- **Material Power & Speed Test Grid SVG (110×85 mm, Color-Coded Layers):** [downloads/kerfquote-laser-material-test-grid.svg](downloads/kerfquote-laser-material-test-grid.svg) · [Interactive Download & Guide (EN)](https://250047749.xyz/free-laser-material-test-grid-svg/) · [Interaktive Vorlage & Anleitung (DE)](https://250047749.xyz/de/free-laser-material-test-grid-svg/)
