---
orphan: true
---

# פתרון: 1. מהירות הקול

<p><a href="../board.html?round=sound">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`332.0`</span> מטר לשנייה.

## הנתונים

```python
import numpy as np
import pandas as pd

log = pd.DataFrame({
    "distance": [17, 17, 34, 34, 51, 51],
    "time":     [0.10, 0.10, 0.20, np.nan, 0.30, 0.34],
})
```

## סעיף אחר סעיף

**א.** הפונקציה מחזירה את הנוסחה. כשמעבירים לה עמודות, החישוב נעשה בכל השורות בבת אחת, ובשורה שבה הזמן הוא <span dir="ltr">`NaN`</span> גם המהירות יוצאת <span dir="ltr">`NaN`</span>.

```python
def speed_of_sound(d, t):
    """Speed of sound (m/s) from the echo time."""
    return 2 * d / t


print(speed_of_sound(17, 0.1))      # 340.0
# (A)
log["speed"] = speed_of_sound(log["distance"], log["time"])
print(log)
#    distance  time  speed
# 0        17  0.10  340.0
# 1        17  0.10  340.0
# 2        34  0.20  340.0
# 3        34   NaN    NaN
# 4        51  0.30  340.0
# 5        51  0.34  300.0
```

**ב.** המסכה בוחרת את שתי השורות שבהן המרחק 51, והן נשארות עם האינדקס המקורי שלהן, 4 ו-5. הן לא ממוספרות מחדש מ-0.

```python
#    distance  time  speed
# 4        51  0.30  340.0
# 5        51  0.34  300.0
```

**ג.** השגיאה בשורה 1. <span dir="ltr">`sum()`</span> מדלג על ה-<span dir="ltr">`NaN`</span>, אבל <span dir="ltr">`len(log)`</span> סופר את כל 6 השורות, ולכן הסכום, 1660, מתחלק ב-6 במקום ב-5. <span dir="ltr">`mean()`</span> מדלג על ה-<span dir="ltr">`NaN`</span> גם בסכום וגם בספירה.

```python
mean_speed = log["speed"].mean()      # line 1, fixed
```

**ד.** הסכום, 1660, מתחלק ב-5 המדידות שנרשמו, והתוצאה היא 332.

```python
print(f"{mean_speed:.2f}")            # 332.00
```

**ה.** השורה היא (B): הממוצע בכל מרחק. ב-51 מטר הממוצע של 340 ו-300 הוא 320. (A) הייתה מדפיסה 340.0 בכל שלוש השורות, כי בכל מרחק המהירות הגדולה היא 340. (C) מקבצת לפי המהירות: היו בה שתי שורות, 300.0 ו-340.0, עם מרחקים ממוצעים. (D) סופרת מדידות: 2, 1 ו-2, כי <span dir="ltr">`count()`</span> לא סופר את ה-<span dir="ltr">`NaN`</span>.

**הגשה.**

```python
v_sound = log["speed"].mean()
print(v_sound)                                           # 332.0
```

## תשובות שגויות נפוצות

- **276.67:** חלוקה ב-<span dir="ltr">`len(log)`</span>, כולל השורה שבה הזמן לא נרשם (סעיף ג).
- **333.33:** הממוצע של שלושת הממוצעים מסעיף ה. כך לכל מרחק יש אותו משקל, אף שב-34 מטר נרשמה מדידה אחת בלבד.
- **320.0:** הממוצע ב-51 מטר בלבד.
- **340.0:** המהירות ברוב השורות, ולא הממוצע.

<p><a href="../board.html?round=sound">→ חזרה ללוח התשובות</a></p>
