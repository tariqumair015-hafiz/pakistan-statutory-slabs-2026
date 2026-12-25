# Pakistan Statutory Tax & Utility Slabs (2026–27) — Open JSON Dataset

Machine-readable, clean JSON datasets for Pakistani developers building payroll, billing, and fintech apps — maintained by **[PakDigitalz](https://pakdigitalz.com)**.

## Datasets Included

| File | Coverage | Official Basis |
| :--- | :--- | :--- |
| [`data/fbr-salary-slabs-ty2027.json`](./data/fbr-salary-slabs-ty2027.json) | FBR Salaried Income Tax Slabs (Tax Year 2027 / FY 2026–27) | [fbr.gov.pk](https://fbr.gov.pk) |
| [`data/nepra-electricity-slabs-2026.json`](./data/nepra-electricity-slabs-2026.json) | NEPRA Domestic Tariff A-1 (Lifeline, Protected, Unprotected + surcharges) | NEPRA S.R.O. 279(I)/2026 & S.R.O. 1501(I)/2026 |
| [`data/ogra-gas-slabs-2026.json`](./data/ogra-gas-slabs-2026.json) | OGRA Domestic Gas Slabs for SNGPL & SSGC (`Hm³` to `MMBTU`, fixed charges, 18% GST) | [ogra.org.pk](https://www.ogra.org.pk/) / SNGPL / SSGC |

## Free Interactive Web Calculators

Need a fast, privacy-first browser calculator instead of writing code? Every calculator runs client-side at **[PakDigitalz.com](https://pakdigitalz.com)**:

- **Tax & Salary:** [FBR Salary Tax Calculator](https://pakdigitalz.com/salary-tax-calculator) · [Custom Duty Calculator Pakistan](https://pakdigitalz.com/custom-duty-calculator-pakistan) · [Gratuity Calculator Pakistan](https://pakdigitalz.com/gratuity-calculator-pakistan) · [Zakat Calculator Pakistan](https://pakdigitalz.com/zakat-calculator)
- **Mobile & Telecom:** [PTA Tax Calculator](https://pakdigitalz.com/pta-tax-calculator) · [Jazz/Zong/Telenor/Ufone Balance Calculator](https://pakdigitalz.com/jazz-balance-calculator)
- **Electricity & Gas Bills:** [LESCO](https://pakdigitalz.com/lesco-bill-calculator) · [IESCO](https://pakdigitalz.com/iesco-bill-calculator) · [MEPCO](https://pakdigitalz.com/mepco-bill-calculator) · [GEPCO](https://pakdigitalz.com/gepco-bill-calculator) · [FESCO](https://pakdigitalz.com/fesco-bill-calculator) · [K-Electric](https://pakdigitalz.com/k-electric-bill-calculator) · [SNGPL Gas](https://pakdigitalz.com/sngpl-bill-calculator) · [SSGC Gas](https://pakdigitalz.com/ssgc-bill-calculator)
- **University Admissions:** [UET ECAT](https://pakdigitalz.com/uet-aggregate-calculator) · [FAST-NUCES](https://pakdigitalz.com/fast-aggregate-calculator) · [NUMS](https://pakdigitalz.com/nums-aggregate-calculator) · [PU Lahore](https://pakdigitalz.com/pu-aggregate-calculator) · [COMSATS](https://pakdigitalz.com/comsats-aggregate-calculator) · [IBCC Equivalence](https://pakdigitalz.com/ibcc-equivalence-calculator)

## Quick Usage Examples

### JavaScript / Node.js
```js
import fbrData from "./data/fbr-salary-slabs-ty2027.json" with { type: "json" };

function calculateSalaryTax(annualPKR) {
  let tax = 0;
  for (const s of fbrData.slabs) {
    if (annualPKR > s.min) {
      const upper = s.max ?? Infinity;
      const taxable = Math.min(annualPKR, upper) - s.min;
      tax += Math.round(taxable * s.rate);
    }
  }
  return tax;
}

console.log(calculateSalaryTax(1800000)); // 72000
```

### Python
```python
import json

with open("data/ogra-gas-slabs-2026.json", encoding="utf-8") as f:
    gas = json.load(f)

def hm3_to_mmbtu(hm3, gcv=gas["conversion"]["defaultGcv"]):
    return (hm3 * gas["conversion"]["cubicFeetPerHm3"] * gcv) / 1_000_000

print(round(hm3_to_mmbtu(0.5), 3))  # 1.748
```

## Disclaimer

Always verify official statutory notifications (FBR Finance Acts, NEPRA S.R.O.s, OGRA determinations, and PTA DIRBS valuations) before legal, accounting, or commercial filings.

## License

MIT — © [PakDigitalz](https://pakdigitalz.com)
