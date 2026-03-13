# pediatric-growth-calc

A TypeScript library for calculating pediatric growth percentiles, z-scores, growth velocity, and target height using the LMS (Lambda-Mu-Sigma) method. Works with WHO, CDC, and other growth reference datasets.

## Installation

```bash
npm install pediatric-growth-calc
```

## Features

- **Z-score & percentile calculation** from any LMS-based growth reference
- **Measurement prediction** from z-scores (inverse LMS)
- **LMS interpolation** for exact ages between reference data points
- **Growth velocity** between two measurements
- **Target height** (mid-parental height) using the Tanner method
- **Corrected age** for preterm infants
- **Age unit conversion** between days, weeks, months, and years
- Zero runtime dependencies
- Full TypeScript type safety

## Quick Start

```typescript
import {
  measurementToZScore,
  zScoreToPercentile,
  interpolateLMS,
  calculateGrowth,
  targetHeight,
  growthVelocity,
  correctedAge,
} from 'pediatric-growth-calc';
import type { GrowthCurve } from 'pediatric-growth-calc';
```

## API

### `measurementToZScore(value: number, lms: LMSDataPoint): number`

Calculate the z-score for a given measurement using LMS parameters.

```typescript
import { measurementToZScore } from 'pediatric-growth-calc';

// WHO weight-for-age boys at birth: L=0.3487, M=3.3464, S=0.14602
const zScore = measurementToZScore(3.8, { age: 0, l: 0.3487, m: 3.3464, s: 0.14602 });
// zScore ~ 0.87
```

### `zScoreToMeasurement(zScore: number, lms: LMSDataPoint): number`

Calculate the measurement value corresponding to a given z-score.

```typescript
import { zScoreToMeasurement } from 'pediatric-growth-calc';

const weight = zScoreToMeasurement(0, { age: 0, l: 0.3487, m: 3.3464, s: 0.14602 });
// weight = 3.3464 (the median)
```

### `interpolateLMS(age: number, curve: GrowthCurve): LMSDataPoint`

Interpolate LMS parameters for an exact age from a growth curve dataset. Uses linear interpolation between the two nearest data points.

```typescript
import { interpolateLMS } from 'pediatric-growth-calc';

const lms = interpolateLMS(1.5, myCurve);
// Returns interpolated L, M, S values for age 1.5
```

### `calculateGrowth(value: number, age: number, curve: GrowthCurve): GrowthResult`

All-in-one function: calculate z-score, percentile, and median for a measurement at a given age.

```typescript
import { calculateGrowth } from 'pediatric-growth-calc';

const result = calculateGrowth(8.5, 6, whoWeightForAgeBoys);
// { zScore: 0.73, percentile: 76.7, median: 7.934 }
```

### `zScoreToPercentile(zScore: number): number`

Convert a z-score to a percentile (0--100) using the standard normal CDF.

```typescript
import { zScoreToPercentile } from 'pediatric-growth-calc';

zScoreToPercentile(0);     // 50
zScoreToPercentile(-1.96); // ~2.5
zScoreToPercentile(1.96);  // ~97.5
```

### `percentileToZScore(percentile: number): number`

Convert a percentile (0--100, exclusive) to a z-score.

```typescript
import { percentileToZScore } from 'pediatric-growth-calc';

percentileToZScore(50);   // 0
percentileToZScore(97.5); // ~1.96
```

### `targetHeight(fatherHeight, motherHeight, sex, rangeCm?): TargetHeightResult`

Calculate genetic target height (mid-parental height) using the Tanner method.

```typescript
import { targetHeight } from 'pediatric-growth-calc';

const result = targetHeight(180, 165, 'male');
// { targetHeight: 179, lowerBound: 170.5, upperBound: 187.5 }
```

**Formulas:**
- Boys: (father + mother + 13) / 2
- Girls: (father + mother - 13) / 2
- Range: target +/- 8.5 cm (configurable)

### `growthVelocity(value1, age1, value2, age2, unit?, perUnit?): GrowthVelocityResult`

Calculate growth velocity between two measurements.

```typescript
import { growthVelocity } from 'pediatric-growth-calc';

const result = growthVelocity(75, 12, 87, 24, 'cm', 'years');
// { velocity: 12, timeUnit: 'years', measurementUnit: 'cm' }
```

### `ageInMonths(birthDate: Date, measurementDate: Date): number`

Calculate chronological age in months.

### `correctedAge(birthDate, measurementDate, gestationalWeeks, limit?): CorrectedAge`

Calculate corrected age for preterm infants. Correction is applied up to 24 months by default.

```typescript
import { correctedAge } from 'pediatric-growth-calc';

const result = correctedAge(
  new Date(2024, 0, 1),
  new Date(2024, 6, 1),
  32 // born at 32 weeks
);
// result.correctedMonths will be ~4.2 (6 months minus 8 weeks correction)
```

### `convertAge(age, from, to): number`

Convert age between units: `'days'`, `'weeks'`, `'months'`, `'years'`.

```typescript
import { convertAge } from 'pediatric-growth-calc';

convertAge(24, 'months', 'years'); // ~2
convertAge(1, 'years', 'weeks');   // ~52.18
```

## LMS Method

This library implements the LMS method (Cole & Green, 1992) used by the WHO and CDC growth references. The three parameters at each age are:

| Parameter | Meaning |
|-----------|---------|
| **L** (Lambda) | Box-Cox transformation power |
| **M** (Mu) | Median |
| **S** (Sigma) | Coefficient of variation |

**Z-score formula:**

- If L is not 0: `Z = ((X/M)^L - 1) / (L * S)`
- If L = 0: `Z = ln(X/M) / S`

Where X is the measured value.

## Types

The library exports the following TypeScript types:

- `LMSDataPoint` -- L, M, S values for a single age point
- `GrowthCurve` -- complete dataset with metadata and LMS data array
- `GrowthResult` -- z-score, percentile, and median
- `TargetHeightResult` -- target height with upper/lower bounds
- `GrowthVelocityResult` -- velocity with units
- `CorrectedAge` -- chronological and corrected age for preterm infants

## Disclaimer

This library is intended for educational and informational purposes. It is **not** a medical device and should **not** be used as the sole basis for clinical decisions. Growth assessment should always be performed by qualified healthcare professionals using validated reference data and clinical judgment.

## License

[MIT](LICENSE)
