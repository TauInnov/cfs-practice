---
orphan: true
---

# פתרון: 3. זיהוי חומר לפי צפיפות

<p><a href="../board.html?round=density">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`7.84`</span> גרם לסנטימטר מעוקב. B הוא ברזל.

## הנתונים

```python
import numpy as np
import pandas as pd

log = pd.DataFrame({
    "material": ["A", "A", "B", "B", "B", "C", "C"],
    "mass":     [27.0, 55.0, 78.0, 157.6, np.nan, 88.0, 180.0],
    "volume":   [10, 20, 10, 20, 5, 10, 20],
})
known = {"aluminium": 2.7, "iron": 7.9, "copper": 9.0}
```

## סעיף אחר סעיף

**א.** בכל סיבוב מחושב המרחק בין הצפיפות בטבלה ל-8.5. אם הוא קטן מהקטן ביותר עד עכשיו, שני המשתנים <span dir="ltr">`best`</span> מתעדכנים. ברזל מחליף את האלומיניום (0.6 קטן מ-5.8), ונחושת מחליפה את הברזל (0.5 קטן מ-0.6).

```python
#  name         diff     best_name     best_diff
#  (start)       -       ""            1000.0
#  aluminium    5.8      "aluminium"   5.8
#  iron         0.6      "iron"        0.6
#  copper       0.5      "copper"      0.5
#
# returned: "copper"
```

**ב.** עבור 7.84 המרחק מהפלדה הוא 0.01, קטן מ-0.06 של הברזל, ולכן מוחזר <span dir="ltr">`"steel"`</span>. עבור 8.5 המרחק מהפלדה הוא 0.65, גדול מ-0.5 של הנחושת, ולכן התשובה לא משתנה: <span dir="ltr">`"copper"`</span>.

```python
# steel
# copper
```

**ג.** <span dir="ltr">`small`</span> שומר את התוויות 0, ‏2 ו-5, ו-<span dir="ltr">`large`</span> את התוויות 1, ‏3 ו-6. חיסור של שתי סדרות מתאים בין ערכים לפי התווית, ואין אף תווית משותפת. לכן שורה 5 מדפיסה 6 ערכים, כולם <span dir="ltr">`NaN`</span>, ושורה 7 מדפיסה <span dir="ltr" style="white-space:nowrap">`largest change: nan`</span>.

**ד.** השגיאה בשורה 4. <span dir="ltr">`to_numpy()`</span> מוריד את התוויות, והחיסור נעשה לפי הסדר.

```python
change = large.to_numpy() - small.to_numpy()  # line 4, fixed
print(change)                                  # [0.05 0.08 0.2 ]
```

**ה.** ההפרש הגדול ביותר הוא 0.2, והפורמט <span dir="ltr">`.2f`</span> מדפיס שתי ספרות אחרי הנקודה.

```python
biggest = change.max()
print(f"largest change: {biggest:.2f}")   # largest change: 0.20
```

**ו.** <span dir="ltr">`groupby`</span> נותן את הצפיפות הממוצעת של כל חומר, והדגימה שבה המסה לא נרשמה לא נספרת. הלולאה עוברת על שמות החומרים, ושולפת מהסדרה את הממוצע לפי השם.

```python
means = log.groupby("material")["rho"].mean()
# means: A 2.725, B 7.84, C 8.9
for m in log["material"].unique():
    name = closest(means.loc[m], known)
    print(f"{m}: {name}")
# A: aluminium
# B: iron
# C: copper
```

**הגשה.**

```python
rho_b = means.loc["B"]
print(rho_b)                                             # 7.84
```

## תשובות שגויות נפוצות

- **5.23:** חלוקה ב-3 דגימות של B, כולל זו שבה המסה לא נרשמה.
- **7.8:** הצפיפות בדגימה הקטנה של B בלבד.
- **7.9:** הצפיפות של ברזל מהטבלה, ולא הממוצע שנמדד.
- **8.9:** הצפיפות הממוצעת של C.

<p><a href="../board.html?round=density">→ חזרה ללוח התשובות</a></p>
