---
orphan: true
---

# פתרון: 1. זיהוי מתכת לפי החום הסגולי

<p><a href="../board.html?round=calorimetry">→ חזרה ללוח התשובות</a></p>

**התשובה: `CuPbAlFeAg`.** קובייה A עשויה נחושת, B עופרת, C אלומיניום, D ברזל ו-E כסף. המדידה של קובייה F לא תקינה: הטמפרטורה הסופית שלה, 18.6°C, נמוכה מהטמפרטורה ההתחלתית של המים.

## הנתונים

הפרמטרים והפונקציה מתא הנתונים בעמוד, שעליהם מבוססות כל השורות בהמשך:

<div dir="ltr" style="text-align: left">

```python
c_w = 4.186       # specific heat of water: energy to heat 1 g of water by 1 C (J/(g*C))
m_w = 100.0       # mass of the water in the cup (g)
T_w = 20.0        # temperature of the water before the cube goes in (C)
T_hot = 100.0     # temperature of every cube when it goes in, after the boiling water (C)

# specific heat (J/(g*C)) of five metals, by chemical symbol
c_table = {"Al": 0.897, "Fe": 0.449, "Cu": 0.385, "Ag": 0.235, "Pb": 0.129}

# the lab notebook: a header line, then one line per cube: its letter, mass (g), and final temperature (C)
with open("samples.txt", "w") as f:
    f.write("sample,mass_g,T_final_C\n")
    f.write("A,150.0,29.7\n")
    f.write("B,250.0,25.7\n")
    f.write("C,60.0,29.1\n")
    f.write("D,120.0,29.1\n")
    f.write("E,200.0,28.1\n")
    f.write("F,80.0,18.6\n")


# the function as it was given to you: a dict from each cube's letter to a tuple (mass, final temperature)
def read_samples(path):
    samples = {}
    with open(path, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            samples[parts[0]] = (parts[1], parts[2])
    return samples
```

</div>

## שלב אחר שלב

הסעיפים כאן זהים לסעיפי העמוד.

**1. קבצים: קריאת המדידות.** לפי המבוא יש שש קוביות, והמסה של A כפול 2 צריכה להיות 300 גרם. בפועל:

<div dir="ltr" style="text-align: left">

```python
samples = read_samples("samples.txt")
print(len(samples))           # 7
print(samples["A"])           # ('150.0', '29.7')
print(samples["A"][0] * 2)    # 150.0150.0

with open("samples.txt", "r") as f:
    lines = f.readlines()
print(len(lines))                       # 7: a header line and 6 cubes
print(lines[0])                         # sample,mass_g,T_final_C
print(lines[1].strip().split(","))      # ['A', '150.0', '29.7']: three strings
```

</div>

שורת הכותרת נקראת כאילו הייתה קובייה, ולכן במילון יש מפתח שביעי, `"sample"`. `split` מחזירה **מחרוזות**, ו-<span dir="ltr">`"150.0" * 2`</span> הוא שרשור של המחרוזת לעצמה, ולא כפל. התיקון:

<div dir="ltr" style="text-align: left">

```python
def read_samples(path):
    samples = {}
    with open(path, "r") as f:
        lines = f.readlines()
    for line in lines[1:]:
        parts = line.strip().split(",")
        samples[parts[0]] = (float(parts[1]), float(parts[2]))
    return samples

samples = read_samples("samples.txt")
len(samples) == 6                       # True
samples["A"] == (150.0, 29.7)           # True
samples["A"][0] * 2 == 300.0            # True
```

</div>

**2. tuples: מנוסחה לפונקציה.**

<div dir="ltr" style="text-align: left">

```python
def specific_heat(m, T_f):
    return m_w * c_w * (T_f - T_w) / (m * (T_hot - T_f))

abs(specific_heat(m_w, 60.0) - c_w) < 1e-12    # True

m, T_f = samples["A"]
specific_heat(m, T_f)                   # about 0.385

samples["A"][0] = 152.0                 # TypeError: 'tuple' object does not support item assignment
samples["A"] = (152.0, samples["A"][1])
samples["A"] == (152.0, 29.7)           # True
```

</div>

ה-tuple הוא immutable, ולכן אי אפשר לשנות את האיבר הראשון שלו. המילון הוא mutable: מותר לשים במפתח `"A"` ערך חדש, tuple אחר. בלי הסוגריים סביב המכנה בנוסחה, פייתון מחלקת ב-`m` ואחר כך **מכפילה** ב-<span dir="ltr">&#8288;$(T_{hot} - T_f)$</span>, ובדיקה (ב) נכשלת.

**3. מילונים.**

<div dir="ltr" style="text-align: left">

```python
print(len(c_table))                     # 5
print(c_table.keys())                   # dict_keys(['Al', 'Fe', 'Cu', 'Ag', 'Pb'])
"Au" in c_table                         # False
print(c_table.get("Au"))                # None
c_table["Au"]                           # KeyError: 'Au'

c_table["Au"] = 0.129
print(len(c_table))                     # 6

valid = [label for label in samples if T_w < samples[label][1] and samples[label][1] < T_hot]
print(valid)                            # ['A', 'B', 'C', 'D', 'E']

c_measured = {}
for label in valid:
    m, T_f = samples[label]
    c_measured[label] = specific_heat(m, T_f)
len(c_measured) == len(valid)           # True
```

</div>

זהב ועופרת שווים בחום הסגולי, ולכן הניסוי הזה לא יכול להבחין ביניהם. בקובייה F, ‏<span dir="ltr">&#8288;$T_f$</span> נמוכה מ-<span dir="ltr">&#8288;$T_w$</span>: לפי המדידה המים **התקררו** כשהכניסו אליהם קובייה חמה, וזה בלתי אפשרי. הנוסחה הייתה נותנת לה חום סגולי שלילי, כ-0.09-.

**4. קריאת קוד ו-f-strings.** הפונקציה מחזירה tuple של שני ערכים: הסמל של המתכת הקרובה ביותר (מחרוזת), וההפרש (מספר). `best_diff` שומר את ההפרש הקטן ביותר שנמצא עד עכשיו.

<div dir="ltr" style="text-align: left">

```python
closest_metal(0.40)                     # ('Cu', 0.015...)
closest_metal(0.129)                    # ('Pb', 0.0)

for label, c in c_measured.items():
    symbol, diff = closest_metal(c)
    Q = m_w * c_w * (samples[label][1] - T_w)
    print(f"{label}: Q = {Q:.2e} J, c = {c:.3f} -> {symbol}")
# A: Q = 4.06e+03 J, c = 0.380 -> Cu
# B: Q = 2.39e+03 J, c = 0.128 -> Pb
# C: Q = 3.81e+03 J, c = 0.895 -> Al
# D: Q = 3.81e+03 J, c = 0.448 -> Fe
# E: Q = 3.39e+03 J, c = 0.236 -> Ag
```

</div>

הלולאה עוברת על המפתחות לפי סדר ההכנסה, ועופרת הוכנסה לפני זהב. אצל זהב ההפרש **שווה** להפרש הטוב ביותר, ולא **קטן** ממנו, ולכן `<` לא מחליף את עופרת. כך גם קובייה B מזוהה כעופרת.

**5. קבצים: כתיבת התוצאות.**

<div dir="ltr" style="text-align: left">

```python
with open("results.txt", "w") as f:
    for label, c in c_measured.items():
        symbol, diff = closest_metal(c)
        f.write(f"{label},{symbol},{c:.3f}\n")

with open("results.txt", "r") as f:
    print(f.read())                     # A,Cu,0.380  B,Pb,0.128  ...  one line each

metals = ""
with open("results.txt", "r") as f:
    for line in f:
        parts = line.strip().split(",")
        metals = metals + parts[1]
print(metals)                           # CuPbAlFeAg
```

</div>

בלי `"\n"` כל התוצאות היו נכתבות בשורה אחת ארוכה, והקריאה בלולאה הייתה מוצאת שורה אחת בלבד. במצב `"a"` הכתיבה השנייה הייתה **מוסיפה** חמש שורות לסוף הקובץ במקום להחליף אותו, ו-`metals` הייתה מכילה כל סמל פעמיים.

## מה עומד מאחורי זה

כל מה שנקרא מקובץ טקסט הוא מחרוזת, כולל שורת כותרת. צריך לדלג על מה שאינו נתונים, ולהמיר מספרים בעצמכם. כשכותבים לקובץ, f-string קובע בדיוק איך כל מספר ייראה, ו-`"\n"` מפריד בין השורות.

tuple מתאים לנתונים של מדידה אחת, שלא אמורים להשתנות; כדי "לתקן" מדידה יוצרים tuple חדש. מילון מתאים לחיפוש לפי שם, והסדר שלו הוא סדר ההכנסה: גם זה יכול להשפיע על התוצאה, כמו בשוויון בין זהב לעופרת.

## תשובות שגויות נפוצות

- **`CuPbAlFeAgPb`:** גם קובייה F, בלי לבדוק את אי השוויון (סעיף 3).
- **`CuAuAlFeAg`:** זהב נבחר במקום עופרת, למשל אם הוכנס לטבלה לפני עופרת, או עם `<=` במקום `<`.
- **`AlAlAlAlAl`:** הנוסחה בלי סוגריים סביב המכנה (סעיף 2).
- **`CuPbAlFeAgCuPbAlFeAg`:** הקובץ נכתב פעמיים במצב `"a"` (סעיף 5).

## למי שסיים

<div dir="ltr" style="text-align: left">

```python
molar_mass = {"Al": 26.98, "Fe": 55.85, "Cu": 63.55, "Ag": 107.87, "Pb": 207.2}
with open("results.txt", "r") as f:
    for line in f:
        label, symbol, c = line.strip().split(",")
        print(f"{symbol}: {float(c) * molar_mass[symbol]:.1f}")
# Cu 24.1, Pb 26.5, Al 24.1, Fe 25.0, Ag 25.5

results = {}
for label in ["A", "B", "A"]:
    results[label] = len(results)
print(results)                          # {'A': 2, 'B': 1}
```

</div>

בכל המתכות המכפלה קרובה ל-25: לכל **אטום** של מתכת יש בערך אותו חום סגולי. בקוד של (ב), בסיבוב השלישי המפתח `"A"` כבר קיים, ולכן ההשמה **מחליפה** את הערך שלו (מ-0 ל-2) ולא מוסיפה מפתח חדש.

<p><a href="../board.html?round=calorimetry">→ חזרה ללוח התשובות</a></p>
