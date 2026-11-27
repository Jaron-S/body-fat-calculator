# Body Fat Calculator

A body fat calculator that runs one set of tape and skinfold measurements through three estimation methods and shows where they agree.

## What it does

- Takes up to three readings per measurement site and averages them, so one sloppy tape or caliper reading doesn't skew the result
- Estimates body fat with three methods:
  - **Relative Fat Mass (RFM)**, from height and waist
  - **U.S. Navy** (Hodgdon & Beckett), from height, neck and waist, plus hips for women
  - **Jackson & Pollock 3-site skinfold**
- Combines them into one adjusted estimate: when all three are available, it averages the two closest results and flags the third as the outlier
- Calculates FFMI (fat-free mass index) from weight and body fat
- Includes measurement instructions for men and women

## Tech

Next.js, React, TypeScript, Tailwind CSS and shadcn/ui. The formulas live in `utils/bodyFatCalculations.ts`.

## Running it locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.
