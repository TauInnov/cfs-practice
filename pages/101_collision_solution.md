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
    "m1":      [1, 1, 1, 1, 2, 3],
    "m2":      [1, 1, 3, 3, 2, 2],
    "v1":      [4, 6, 4, 8, 4, 5],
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

**ב.** <span dir="ltr">`groupby`</span> מקבץ את השורות לפי <span dir="ltr">`m2`</span>, שתי שורות לכל מסה, ובתוצאה יש ערך אחד לכל מסה. במסה 1 הממוצע של 2.0 ו-2.5 הוא 2.25, במסה 2 שני הערכים הם 2.0, ובמסה 3 הממוצע של 1.0 ו-1.5 הוא 1.25.

```python
# 1    2.25
# 2    2.00
# 3    1.25
```

**ג.** ההפסדים הם 0, ‏0.5, ‏0, ‏0.5, ‏0 ו-1.0. <span dir="ltr" style="white-space:nowrap">`range(len(log) - 1)`</span> הוא <span dir="ltr">`range(5)`</span>: הלולאה עוברת על השורות 0 עד 4 ומדלגת על השורה האחרונה, ולכן שורה 6 מדפיסה <span dir="ltr">`0.5`</span> ולא 1.0.

**ד.** השגיאה בשורה 3: הלולאה צריכה לעבור על כל השורות. הקוד השגוי טועה כשההפסד הגדול ביותר נמצא בשורה האחרונה, כמו כאן.

```python
log["loss"] = log["pred"] - log["v_after"]
worst = 0
for i in range(len(log)):                # line 3, fixed
    if log.loc[i, "loss"] > worst:
        worst = log.loc[i, "loss"]
print(worst)                             # 1.0
```

**ה.** <span dir="ltr">`idxmax()`</span> מחזיר את התווית של הערך הגדול ביותר, כאן המסה, ולא את ההפסד עצמו.

```python
mean_loss = log.groupby("m2")["loss"].mean()
print(mean_loss)
# m2
# 1    0.25
# 2    0.50
# 3    0.25
# Name: loss, dtype: float64
print(mean_loss.idxmax())                                # 2
print(len(log[log["loss"] == 0]))                        # 3
```

**הגשה.**

```python
worst_mean = mean_loss.max()
print(worst_mean)                                        # 0.5
```

## תשובות שגויות נפוצות

- **1.0:** ההפסד הגדול ביותר בהתנגשות אחת, ולא הממוצע הגדול ביותר. אותו ערך מתקבל גם מקיבוץ לפי <span dir="ltr">`m1`</span> במקום <span dir="ltr">`m2`</span>.
- **2:** המסה, שמחזיר <span dir="ltr">`idxmax()`</span>, ולא ההפסד.
- **0.33:** ההפסד הממוצע על כל ההתנגשויות, בלי קיבוץ.
- **0.25:** הממוצע הראשון בפלט של סעיף ה, ולא הגדול מביניהם.

<p><a href="../board.html?round=collision">→ חזרה ללוח התשובות</a></p>
