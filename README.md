# Life Insurance Underwriting Rules Engine

## Overview

This project provides an automated rules engine for life insurance underwriting, designed to standardize and streamline the evaluation of risk factors in life insurance applications. The engine uses a JSON-based rules structure that can be easily integrated into existing underwriting systems.

## Current Implementation (v1.0)

The initial iteration focuses on **substance abuse risk factors** from the non-medical risk category, covering 9 major domains:

1. **Tobacco/Nicotine Products** - Including cigarettes, vaping, and cessation products
2. **Alcohol** - From social use to abuse history
3. **Marijuana/Cannabis** - Recreational and medical use
4. **Opioids** - Prescription and illicit use
5. **Stimulants** - Including cocaine, methamphetamine, and ADHD medications
6. **Benzodiazepines/Sedatives** - Prescribed and non-prescribed use
7. **Hallucinogens** - LSD, psilocybin, and similar substances
8. **Inhalants** - Volatile substances and aerosols
9. **Prescription Drug Abuse** - Misuse of prescribed medications

### Key Features

- **Standardized Loading Scale**: Uses industry-standard table ratings (each level adds 25% to base rate)
- **Comprehensive Rule Sets**: Each substance domain includes specific rules based on:
  - Status (current/former/never)
  - Last use date
  - Quit date
  - Frequency of use
  - Severity
- **Carrier Flexibility**: While providing general guidelines, acknowledges carrier-specific variations
- **Evidence-Based**: Rules synthesized from major insurance carriers and industry publications

## Project Structure

```
rule-builder/
├── README.md
├── pyproject.toml
├── src/
│   └── rule_builder/
│       └── substance_use/
│           ├── life_insurance_underwriting_rules.json  # Main rules engine data
│           └── life_insurance_underwriting_rules.md    # Human-readable documentation
└── tests/
```

## Future Iterations

Planned expansions will include:

### Non-Medical Risk Factors
- **Occupation and Hobbies** - High-risk occupations and dangerous activities
- **Driving History** - DUI/DWI, violations, and accidents
- **Criminal History** - Felonies and misdemeanors
- **Foreign Travel** - High-risk destinations and residence
- **Aviation** - Private pilots and aviation activities
- **Financial History** - Bankruptcy and credit issues

### Medical Risk Factors
- **Cardiovascular Conditions** - Heart disease, hypertension, stroke
- **Cancer History** - Various types and stages
- **Diabetes** - Type 1 and Type 2
- **Mental Health** - Depression, anxiety, bipolar disorder
- **Respiratory Conditions** - Asthma, COPD, sleep apnea
- **Neurological Conditions** - Epilepsy, MS, Parkinson's
- **Gastrointestinal Disorders** - Crohn's, ulcerative colitis
- **Kidney and Liver Disease**
- **Build and BMI** - Height/weight considerations

## Usage

The rules engine is designed to be integrated into existing underwriting systems. The JSON structure provides:

- Unique rule IDs for traceability
- Clear loading percentages for premium calculation
- Classification guidelines (Standard, Preferred, Table ratings)
- Special considerations and carrier variations

## Data Format

Each rule contains:
```json
{
  "rule_id": "unique_identifier",
  "status": "current/former/never",
  "frequency": "level_of_use",
  "loading": "percentage_increase",
  "classification": "risk_classification",
  "notes": "additional_context"
}
```

## Contributing

When adding new risk domains:
1. Follow the existing JSON structure
2. Include evidence-based sources
3. Provide both percentage loadings and table ratings
4. Document special considerations
5. Test rules against known underwriting scenarios

## License

[License information to be added]

## Disclaimer

This rules engine provides general guidelines based on industry standards. Individual insurance carriers have unique underwriting guidelines, and final underwriting decisions should always involve carrier-specific rules and human oversight.