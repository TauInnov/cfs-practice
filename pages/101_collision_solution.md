---
orphan: true
---

# פתרון: 2. שימור תנע בהתנגשות

<p><a href="../board.html?round=collision">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`0.5`</span> מטר לשנייה, כשמסת הדסקית העומדת היא 2 קילוגרם.

## הנתונים

```python
import numpy as np
import pandas as pd

log = pd.DataFrame({
    "m1":      [1, 1, 1, 1, 2, 2],
    "m2":      [1, 1, 3, 3, 2, 2],
    "v1":      [4, 6, 4, 8, 4, 6],
    "v_after": [2.0, 2.5, 1.0, 1.5, 2.0, 2.0],
})
```

## סעיף אחר סעיף

**א.** הפונקציה מחזירה את הנוסחה, וכשמעבירים לה שלוש עמודות היא מחשבת את כל השורות בבת אחת.

```python
def common_speed(m1, m2, v1):
    """Speed (m/s) of the two discs after they stick together."""
    return m1 * v1 / (m1 + m2)


print(common_speed(1, 3, 8))        # 2.0
# (A)
log["pred"] = common_speed(log["m1"], log["m2"], log["v1"])
print(log["pred"].to_numpy())       # [2. 3. 1. 2. 2. 3.]
```

**ב.** <span dir="ltr">`groupby`</span> מקבץ את השורות לפי <span dir="ltr">`m1`</span>: ארבע שורות עם 1 ושתיים עם 2. הממוצע של 4, ‏6, ‏4 ו-8 הוא 5.5, והממוצע של 4 ו-6 הוא 5.0. השורה הראשונה בפלט היא שם העמודה שלפיה קיבצו, והאחרונה היא שם העמודה שממצעים וסוג הערכים.

```python
# m1
# 1    5.5
# 2    5.0
# Name: v1, dtype: float64
```

**ג.** ההפסדים הם 0, ‏0.5, ‏0, ‏0.5, ‏0 ו-1.0. <span dir="ltr" style="white-space:nowrap">`range(len(log) - 1)`</span> הוא <span dir="ltr">`range(5)`</span>: הלולאה עוברת על השורות 0 עד 4 ומדלגת על השורה האחרונה, ולכן שורה 6 מדפיסה <span dir="ltr">`0.5`</span>. השגיאה בשורה 3. הקוד טועה כשההפסד הגדול ביותר נמצא בשורה האחרונה, כמו כאן.

```python
log["loss"] = log["pred"] - log["v_after"]
worst = 0
for i in range(len(log)):                # line 3, fixed
    if log.loc[i, "loss"] > worst:
        worst = log.loc[i, "loss"]
print(worst)                             # 1.0
```

**ד.**

```python
print(log["loss"].max())                                 # 1.0
print(log.groupby("m2")["loss"].mean())
# m2
# 1    0.25
# 2    0.50
# 3    0.25
# Name: loss, dtype: float64
print(len(log[log["loss"] == 0]))                        # 3
```

**הגשה.**

```python
worst_mean = log.groupby("m2")["loss"].mean().max()
print(worst_mean)                                        # 0.5
```

## תשובות שגויות נפוצות

- **1.0:** ההפסד הגדול ביותר בהתנגשות אחת, ולא הממוצע הגדול ביותר.
- **0.33:** ההפסד הממוצע על כל ההתנגשויות, בלי קיבוץ.
- **0.25:** הממוצע הראשון בפלט של סעיף ד, ולא הגדול מביניהם.

<p><a href="../board.html?round=collision">→ חזרה ללוח התשובות</a></p>
