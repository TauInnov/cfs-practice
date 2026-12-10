---
orphan: true
---

# פתרון: 1. המוקד של עדשה

<p><a href="../board.html?round=lens">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`20.66`</span> ס"מ (שגיאת הממוצע 0.08 ס"מ).

## הנתונים

```python
import io
import numpy as np
import pandas as pd

# the lab log, one row per measurement:
# the lens, the candle distance u and the image distance v (cm)
# (three quote marks let one string run over several lines)
log_text = """run,lens,u_cm,v_cm
1,A,20,19.2
2,A,25,16.3
3,A,30,14.5
4,A,40,13.5
5,A,50,11.8
6,A,20,19.0
7,A,25,15.3
8,A,30,14.0
9,A,40,12.8
10,A,50,12.5
11,B,20,65.2
12,B,25,39.0
13,B,30,31.8
14,B,40,24.2
15,B,50,21.9
16,B,20,63.7
17,B,25,39.4
18,B,30,31.4
19,B,40,24.4
20,B,50,22.7
21,C,20,none
22,C,25,114.4
23,C,30,67.7
24,C,40,42.6
25,C,50,36.4
26,C,20,none
27,C,25,121.5
28,C,30,66.0
29,C,40,42.6
30,C,50,34.2
"""
```

## שלב אחר שלב

**1. מה מודפס.** כל שורה היא מדידה אחת וכל עמודה היא גודל אחד: 30 מדידות, ארבעה גדלים. ב-`dtypes` העמודה `v_cm` אינה מספרית (<span dir="ltr">`str`</span> ב-pandas 3, <span dir="ltr">`object`</span> בגרסאות קודמות), ו-<span dir="ltr">`describe()`</span> מציג רק את `run` ואת `u_cm`, בלי אזהרה. הסיבה: בשתי שורות של עדשה C כתוב ביומן `none`, ותא טקסט אחד הופך את כל העמודה לטקסט. אחרי ההחלפה התאים ריקים, pandas קורא אותם כ-NaN, והעמודה היא `float64`.

```python
print(df["v_cm"].unique())        # 'none' is among the values: the rows with no image
df = pd.read_csv(io.StringIO(log_text.replace("none", "")))
print(df.dtypes)                  # v_cm is now float64
print(df.isna().sum())            # v_cm: 2 missing values, the other columns: 0
```

**2. מלולאה לשורה אחת.** `groupby` מקבץ את השורות לפי העדשה, ו-<span dir="ltr">`mean()`</span> ו-<span dir="ltr">`count()`</span> מצמצמים כל קבוצה לערך אחד. הספירה היא 10, ‏10 ו-8: כמו <span dir="ltr">`v > 0`</span> בלולאה, <span dir="ltr">`count()`</span> לא סופר ערך חסר. בעדשה B עומדות בשני התנאים ארבע המדידות שבהן הנר היה במרחק 40 או 50 ס"מ; כשהנר במרחק 30 ס"מ, הדמות במרחק של כ-31.6 ס"מ. כל תנאי צריך סוגריים משלו.

```python
v_mean = df.groupby("lens")["v_cm"].mean()
v_count = df.groupby("lens")["v_cm"].count()
print(np.all(abs(v_mean.to_numpy() - np.array(v_means)) < 1e-12))      # True
print(np.all(abs(v_count.to_numpy() - np.array(v_counts)) < 1e-12))    # True
print(len(df[(df["lens"] == "B") & (df["u_cm"] >= 30) & (df["v_cm"] < 30)]))   # 4
```

**3. מנוסחה לפונקציה.** מהמשוואה <span dir="ltr">&#8288;$1/f = 1/u + 1/v$</span> יוצא <span dir="ltr">&#8288;$f = uv/(u+v)$</span>, וזו הפונקציה. עמודות של pandas מתנהגות כמו מערכים, ולכן קריאה אחת מחשבת מוקד לכל שורה. בעדשה C, עם הנר במרחק 20 ס"מ, הנר בתוך המוקד של העדשה (כ-20.6 ס"מ). הדמות מדומה, באותו צד של העדשה כמו הנר, ואי אפשר לקבל אותה על מסך. `v_cm` חסר, והמוקד יוצא NaN. זה המצב הנכון: מדידה שלא התקיימה לא הופכת למספר, ו-<span dir="ltr">`mean()`</span> ו-<span dir="ltr">`count()`</span> מדלגים עליה. הספירה היא 10, ‏10 ו-8.

```python
def focal(u, v):
    return u * v / (u + v)

print(focal(30, 30))                               # 15.0
df["f_cm"] = focal(df["u_cm"], df["v_cm"])
print(df["f_cm"].isna().sum())                     # 2: the two rows with no image
print(df.groupby("lens")["f_cm"].count())          # A 10, B 10, C 8
```

**4. קוד שכתב סוכן AI.** הטעות הראשונה: `agg` מבקש <span dir="ltr">`"max"`</span>, המוקד הגדול ביותר בכל עדשה, ולא הממוצע. לעדשה A מודפס 10.09, והממוצע הוא 9.76. הטעות השנייה: <span dir="ltr">`len(df)`</span> הוא 30, מספר השורות בכל הטבלה, ולא מספר המדידות של כל עדשה. השגיאה של עדשה C יוצאת 0.04 במקום 0.08. השורה הנכונה משתמשת ב-<span dir="ltr">`stats["count"]`</span>, כמו ב-11.5.

```python
stats = df.groupby("lens")["f_cm"].agg(["mean", "std", "count"])
sem = stats["std"] / np.sqrt(stats["count"])       # the error of the mean
print(stats)
print(sem)
print(f"lens C: f = {stats.loc['C', 'mean']:.2f} +- {sem.loc['C']:.2f} cm")   # lens C: f = 20.66 +- 0.08 cm
```

## תשובות שגויות נפוצות

- **21.06:** <span dir="ltr">`max`</span> לא תוקן.
- **16.53:** <span dir="ltr">`sum() / len()`</span> על כל עשר השורות של C, כולל שתי השורות בלי דמות.
- **14.85:** ממוצע על כל העדשות יחד, בלי <span dir="ltr">`groupby`</span>.
- **65.68:** הממוצע של מרחק הדמות, <span dir="ltr">`v_cm`</span>, ולא של המוקד.
- **15.29:** השורה של עדשה B.

## למי שסיים

**(א)** ההגדלה הגדולה ביותר, 4.86, במדידה 27: עדשה C, הנר במרחק 25 ס"מ, והדמות במרחק 121.5 ס"מ.

```python
df["m"] = df["v_cm"] / df["u_cm"]
i = df["m"].idxmax()
print(df.loc[i, "run"], df.loc[i, "lens"], df.loc[i, "u_cm"])    # 27 C 25
```

**(ב)** pandas מחשב את סטיית התקן עם <span dir="ltr">`ddof=1`</span>, ו-NumPy עם <span dir="ltr">`ddof=0`</span>: 0.150 מול 0.142. לשגיאת הממוצע מתאימה סטיית התקן של מדגם, ולכן הערך של pandas, כמו ב-`stats`.

```python
print(f_B.to_numpy().std(ddof=1))     # 0.15016245155121724: the same as f_B.std()
```

<p><a href="../board.html?round=lens">→ חזרה ללוח התשובות</a></p>
