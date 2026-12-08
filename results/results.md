| Model | Training | Pen top-1 | Pen top-3 | Pen macro F1 | Air top-1 | Air top-3 | Air macro F1 | Gap (top-1) | Parameters | Latency (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A0 | Pen handwriting, no stroke-width normalization (baseline) | 35.5 | 59.6 | 32.6 | 37.2 | 58.5 | 24.8 | -1.7 | 120,692 | 68.9 |
| A | Pen handwriting, with stroke-width normalization | 78.1 | 91.7 | 78.0 | 75.3 | 82.3 | 54.2 | 2.8 | 120,692 | 70.0 |
| R | Pen handwriting, with stroke-width normalization, ResNet-SE architecture | 90.7 | 97.0 | 90.7 | 80.3 | 85.0 | 57.8 | 10.4 | 341,364 | 67.3 |
| T | Transfer learning: MobileNetV3-Small pretrained on ImageNet | 90.1 | 96.9 | 90.1 | 80.3 | 85.1 | 57.6 | 9.8 | 1,023,812 | 67.6 |

**Accuracy by character group** (mean per-class recall, %)

| Model | Test set | Vowels | Consonants | Digits | Compounds |
| --- | --- | --- | --- | --- | --- |
| A0 | Pen | 34.1 | 37.8 | 59.7 | 22.3 |
| A0 | Air | 32.6 | 34.6 | 51.3 | — |
| A | Pen | 80.4 | 78.2 | 87.8 | 72.7 |
| A | Air | 78.5 | 73.4 | 73.1 | — |
| R | Pen | 92.6 | 90.6 | 95.0 | 88.4 |
| R | Air | 82.8 | 79.6 | 74.8 | — |
| T | Pen | 92.5 | 90.3 | 95.2 | 86.7 |
| T | Air | 83.7 | 78.2 | 79.8 | — |

**Most common mistakes** (true→predicted, count)

* Model A0, pen: চ→ঢ (95), শ→প (90), ঝ→ল (87), প্ত→ঞ (82), ও→৫ (70), ঙ→৫ (63), স→ল (63), স্ক→ম্ব (61)
* Model A0, air-writing: উ→ভ (16), চ→ঢ (16), জ→ভ (12), ঝ→ল (12), ট→ড় (10), ক→ব (9), গ→এ (8), ঊ→ভ (6)
* Model A, pen: ড→ভ (48), ক্ষ→হ্ম (46), ষ্প→ম্প (41), ম্প→ষ্প (38), হ্ম→ক্ষ (35), স→ম (30), খ→থ (26), স্ফ→স্ক (26)
* Model A, air-writing: ঈ→ঙ্গ (3), ট→ঠ (3), ড→ত (3), দ→ং (3), র→ব (3), ঢ়→ঢ (3), ঊ→উ (2), ঔ→ষ্ণ (2)
* Model R, pen: হ্ম→ক্ষ (51), ষ্প→ম্প (27), ভ→ড (24), স্ফ→স্ক (22), ম্প→ষ্প (22), স্ক→স্ফ (16), ড→ভ (15), উ→ঊ (14)
* Model R, air-writing: র→ব (3), ঢ়→ঢ (3), ঈ→ঙ্গ (2), ঘ→য (2), ট→ঠ (2), ড→ত (2), ঢ→ণ (2), ফ→ঠ (2)
* Model T, pen: হ্ম→ক্ষ (53), স্ফ→স্ক (31), ম্প→ষ্প (31), ভ→ড (29), ক্ষ→হ্ম (22), ত→৩ (17), ষ্প→ম্প (17), খ→থ (15)
* Model T, air-writing: ঘ→য (4), ট→ঠ (3), ঢ়→ঢ (3), ৭→ৎ (3), ড→ত (2), ঢ→ত (2), র→ব (2), ং→৭ (2)

Values are percentages; ± is std over seeds. Pen test set: 16611 images; air-writing test set: 893 samples.
