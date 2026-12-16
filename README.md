# MR.BASSAM ALI ALBAHDI (BASSAMNSL88)

**المالك والمشرف الوحيد على هذا المستودع**

- GitHub: [@bassamnsl88](https://github.com/bassamnsl88)
- البريد: bassamnsl88@gmail.com
- المستودع: <https://github.com/bassamnsl88/bitcoin-master>
- النسخة الكاملة من شجرة البيتكوين: <https://github.com/bassamnsl88/bitcoin>

---

## ما هذا المستودع

`bitcoin-master` مستودع تعريفي (landing repository) يجمع:

| المحتوى | الوصف |
|---|---|
| `README.md` | هذا الملف — تعريف المستودع والملكية وخطة العمل |
| `LICENSE` | رخصة MIT كما هي في Bitcoin Core |

الشجرة الكاملة لشيفرة Bitcoin Core (`src/`, `test/`, `doc/`, `contrib/`, `depends/`, `ci/`, `cmake/`, `share/`) موجودة في المستودع الرئيسي: **<https://github.com/bassamnsl88/bitcoin>**

## الأصل والرخصة

هذا العمل مبني على **Bitcoin Core** — <https://github.com/bitcoin/bitcoin> — وهو مشروع مفتوح المصدر برخصة MIT (انظر ملف `LICENSE`). لا يُغيَّر نص الرخصة، ولا تُضاف قيود على ما منحته MIT. اسم Bitcoin وشعاره علامات تخص المجتمع، وليست رخصة.

## التوثيق

- `README.md` — هذا الملف: الملكية، البنية، طريقة العمل.
- `LICENSE` — نص رخصة MIT الكامل.
- في المستودع الرئيسي: `doc/` (بناء، تطوير، إصدارات)، `CONTRIBUTING.md`، `SECURITY.md`، `SECURITY-KEYS.md`، `OWNERS`، `.github/CODEOWNERS`.

## الأمان — ما لا يُرفع أبدًا

لا تُرفع إلى أي مستودع عام، ولا تُذكر في التوثيق، الملفات التالية:

```
HD_WALLET.txt   WIF_KEYS.txt   KEYS.txt   KEYBAL.txt
CANDIDATES.txt  BALANCES.txt   BURN_KEY.txt
burn_2009_state.json   wallet.dat   *.xprv   *.wif   *.pem   *.key
```

هي مستثناة في `.gitignore`، والفحص الآلي في `owner-layer` يرفض أي التزام يحتويها. المفاتيح تبقى على الجهاز فقط، وأي نسخة احتياطية تكون مشفّرة وخارج git.

## طريقة العمل

1. العمل يجري على فرع، لا على `main` مباشرة.
2. كل التزام يحمل اسم المالك: `MR.BASSAM ALI ALNAHDI <bassamnsl88@gmail.com>` (`.mailmap` يوحّد النسب).
3. لا دفع بلا فحص: `python3 scripts/self_check.py` يجب أن ينجح قبله.
4. لا `force-push` ولا `history rewrite` على `main`.

## الحالة

- الإصدار: مسوّدة توثيق أولى.
- الرخصة: MIT.
- المالك: MR.BASSAM ALI ALBAHDI (BASSAMNSL88).

---

<sub>© 2026 MR.BASSAM ALI ALBAHDI — MIT License — هذا الملف موثَّق ومُدار تحت مسؤولية المالك المذكور أعلاه.</sub>

---

## توثيق النصوص المخفية والملكية — BASSAM ALI ALNAHDI (BASSAMNSL88)

- المالك والمشرف الوحيد: **BASSAM ALI ALNAHDI (BASSAMNSL88)** — https://github.com/bassamnsl88 — bassamnsl88@gmail.com
- الترخيص: MIT (LICENSE).
- كل نص مخفي خلف نص ظاهر في هذا المستودع موثّق في [HIDDEN_LAYERS.md](HIDDEN_LAYERS.md) (وهو ملف تعريفي: لا توجد فيه نصوص HTML/CSS مخفية).
