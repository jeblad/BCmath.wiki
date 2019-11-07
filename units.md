# Units

*It is not clear whether units should be implemented.*

The [SI system](https://en.wikipedia.org/wiki/SI_system) uses a *quantity*, a *prefix*, and a *dimension*. The first is a number, the second is a letter, an the last is a product of base units ([The International System of Units (SI)](https://www.bipm.org/utils/common/pdf/si_brochure_8_en.pdf))

dim Q = L<sup>α</sup>M<sup>β</sup>T<sup>γ</sup>I<sup>δ</sup>Θ<sup>ε</sup>N<sup>ζ</sup>J<sup>η</sup>

- L<sup>α</sup> – length and power
- M<sup>β</sup> – mass and power
- T<sup>γ</sup> – time and power
- I<sup>δ</sup> – electric current and power
- Θ<sup>ε</sup> – thermodynamic temperature and power
- N<sup>ζ</sup> – amount of substance and power
- J<sup>η</sup> – luminous intensity and power

Specific sets of base units has their own names, such that [Volt](https://en.wikipedia.org/wiki/Volt) (V) is kg·m²·s⁻³·A⁻¹ and that weight is [kilogram](https://en.wikipedia.org/wiki/) (kg). The last one is defined with a prefix. Some units can be a bit surprising, such as [siemens](https://en.wikipedia.org/wiki/Siemens_(unit)) (S) which is defined as Ω⁻¹ or kg⁻¹⋅m⁻²⋅s³⋅A².

When a value has units, they may be derived units which would be unpacked, or base units that are used as-is. They are extracted to a map before further actions, where each base unit is accumulated for itself.

If units are different during addition and subtraction, then the result will be a NaN.

If the operation is multiplication, then the powers will be added to the accumulators.

If the operation is division or modulus, then the powers from the divisor will be subtracted from the dividend.

Non SI units will be converted into SI units before processing, and then converted back into the same system if possible. Not being able to convert it back is not an error, but the units will then stay as SI units.

Units are the last string of chars in the value, and should have a leading space (?)

- [NIST Special Publication 330 – The International System of Units (SI)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.330-2019.pdf)
- [Wikipedia – Metric prefix](https://en.wikipedia.org/wiki/Metric_prefix)
- [Bureau Internationaldes Poids et Mesures – The InternationalSystem of Units(SI)](https://www.bipm.org/utils/common/pdf/si-brochure/SI-Brochure-9-EN.pdf)
- [Wikipedia – Square metre](https://en.wikipedia.org/wiki/Square_metre)
- [CJK Compatibility](https://www.unicode.org/charts/PDF/U3300.pdf)