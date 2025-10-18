# Life Insurance Underwriting Rules Engine for Substance Abuse

## Executive Summary

This comprehensive framework provides automated underwriting rules for life insurance applications involving substance abuse across 9 major domains. The loadings are based on industry standard table ratings where each table level adds 25% to the standard rate. The framework accounts for key variables including last use date, quit date, status (current/former), frequency, and severity.

## Loading Scale Explanation

- **Base Rate**: Standard Non-Tobacco = 100%
- **Table Ratings**: Each letter/number adds 25% to standard rate (Table A/1 = 125%, Table B/2 = 150%, etc.)
- **Tobacco Rates**: Typically 200-300% of non-tobacco rates

## Domain-Specific Rules

### 1. Tobacco/Nicotine Products

**Current Users**:
- Status: Current (any use within 12 months)
- Loading: 200-300% (Standard Tobacco rates)
- All tobacco/nicotine users including vapers classified as tobacco users regardless of delivery method

**Former Users**:
- 12-24 months quit: 100% loading (Standard Non-Tobacco) with negative cotinine test required
- 2-5 years quit: 0-25% loading (Preferred Non-Tobacco possible)
- 5+ years quit: 0% loading (Preferred Plus possible)

**Special Considerations**:
- Some carriers allow non-smoker rates for occasional cigar use (≤12/year)
- Smokeless tobacco sometimes has intermediate rates

### 2. Alcohol

**Current Users**:
- Social/moderate use: 0% loading
- Current abuse: Automatic decline

**Former Users**:
- 0-24 months sober: Decline
- 2-3 years sober: 150-200% loading (Table 6-8)
- 3-5 years sober: 50-100% loading (Table 2-4)
- 5+ years sober: May approach standard rates

### 3. Marijuana/Cannabis

**Current Users**:
- Occasional use (≤2x/month): Some carriers offer non-tobacco rates
- Daily use: Typically tobacco rates or table rated
- Medical use: Rated on underlying condition, not marijuana use

**Former Users**:
- No waiting period required by most carriers if not current user

### 4. Opioids

**Current Users**:
- Illegal use: Automatic decline
- Legitimate prescription: Rated on underlying condition

**Former Users**:
- 0-5 years clean: Typically declined
- 5-10 years clean: 200-400% loading (Table 8-16)
- 10+ years clean: 100-200% loading (Table 4-8)

**Special Considerations**:
- Methadone/Suboxone maintenance typically declined or heavily loaded

### 5. Stimulants (Cocaine, Methamphetamine)

**Current Users**:
- Illegal use: Automatic decline
- Prescribed ADHD medications: 0-25% loading

**Former Users**:
- 0-5 years clean: Decline
- 5-10 years clean: 150-300% loading (Table 6-12)
- 10+ years clean: 50-150% loading (Table 2-6)

### 6. Benzodiazepines/Sedatives

**Current Users**:
- Prescribed for anxiety: 0-50% loading (Standard to Table 2)
- Prescribed for panic disorder: 25-100% loading (typically prevents Preferred rates)
- Abuse/non-prescribed: Decline

**Former Users**:
- 0-24 months: 100-200% loading
- 2+ years: May qualify for standard rates

### 7-9. Hallucinogens, Inhalants, Prescription Abuse

**General Pattern**:
- Current use: Automatic decline
- 0-5 years clean: Typically declined
- 5+ years clean: Heavy loading (Table 4-12)

## Key Implementation Considerations

1. **Carrier Variation**: Each life insurance company has unique underwriting guidelines, making shopping crucial

2. **Positive Underwriting Factors**:
   - Participation in support groups (AA, NA)
   - Stable employment and living situation
   - No relapses or overdoses
   - Good overall health

3. **Negative Factors**:
   - Multiple substances abused
   - History of overdose
   - Concurrent mental health issues
   - DUI/DWI history
   - Organ damage

4. **Documentation Requirements**:
   - Medical records review
   - Prescription database check
   - Blood/urine tests for current use

## Recommended Data Fields for Rules Engine

```json
{
  "substance_type": "enum",
  "status": ["current", "former", "never", "undisclosed"],
  "last_used": "date/timeframe",
  "quit_date": "date/timeframe", 
  "frequency": ["experimental", "occasional", "regular", "daily", "abuse"],
  "severity": ["low", "moderate", "high", "dependence", "medical_treatment"],
  "treatment_history": "boolean",
  "relapse_history": "boolean",
  "legal_issues": "boolean"
}
```

## Sources and Methodology

This framework synthesizes underwriting guidelines from major life insurance carriers and industry publications. The loadings represent typical ranges, but individual carrier guidelines vary significantly. Working with an independent broker who can shop multiple carriers is essential for finding the most favorable terms.

The research indicates that most insurers require 2-3 years of sobriety minimum for alcohol/drug abuse, though hard drugs like heroin and cocaine typically require 5-10 years clean. Marijuana underwriting has liberalized significantly, with some carriers offering non-tobacco rates for occasional users.