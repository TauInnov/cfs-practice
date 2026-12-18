---
orphan: true
---

# פתרון: 3. מודל של ריצה

<p><a href="../board.html?round=model">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`12.29`</span> שניות.

## הנתונים

```python
import numpy as np

# the code as it was given to you                          # line
push = 7.0         # the runner's push (m/s^2)                # 1
tau = 1.3          # the resistance time (s)                  # 2
dt = 0.01          # the time step (s)                        # 3
n_steps = 2000                                                # 4
v = np.zeros(n_steps)          # speed (m/s)                  # 5
x = np.zeros(n_steps)          # position (m)                 # 6
for n in range(n_steps):                                      # 7
    v[n + 1] = v[n] + (push - v[n] / tau) * dt                # 8
    x[n + 1] = x[n] + v[n]                                    # 9
t = np.arange(n_steps) * dt                                   # 10
print(f"100 m after {t[x >= 100][0]:.2f} s")                  # 11
```

## סעיף אחר סעיף

**א.** שורה (1). `v[0]` נשאר 0, כי הלולאה כותבת רק מ-`v[1]`. ‏<span dir="ltr">&#8288;$v_1 = 0 + (8 - 0) \cdot 0.5 = 4$</span>, ו-<span dir="ltr">&#8288;$v_2 = 4 + (8 - 4/1.25) \cdot 0.5 = 4 + 2.4 = 6.4$</span>. שורה (2) היא מה שיוצא בלי לולאה, <span dir="ltr">`v[1:] = v[:-1] + (push - v[:-1] / tau) * dt`</span>: אגף ימין מחושב פעם אחת, מהאפסים. שורה (3) מתחילה מ-`v[1]`, ושורה (4) שוכחת את ההתנגדות.

```python
# (1)
# v[1] = 0 + (8 - 0 / 1.25) * 0.5 = 4.0
# v[2] = 4.0 + (8 - 4.0 / 1.25) * 0.5 = 4.0 + 4.8 * 0.5 = 6.4
```

**ב.** הלולאה נעצרת ב-<span dir="ltr">`n = 1999`</span>, בסיבוב האחרון: שורה 8 כותבת ל-<span dir="ltr">`v[2000]`</span>, ובמערך יש רק 2000 תאים, 0 עד 1999. ההודעה היא <span dir="ltr">`IndexError: index 2000 is out of bounds for axis 0 with size 2000`</span>. כל סיבוב ממלא את הצעד הבא, ולכן צריך <span dir="ltr">`n_steps - 1`</span> סיבובים, כמו בתבנית 7: שורה 7 צריכה להיות <span dir="ltr">`for n in range(n_steps - 1):`</span>.

```python
print(n)                                         # 1999: the round that writes to v[2000]
v = np.zeros(n_steps)
x = np.zeros(n_steps)
for n in range(n_steps - 1):                     # line 7: n_steps - 1 rounds fill steps 1 to 1999
    v[n + 1] = v[n] + (push - v[n] / tau) * dt
    x[n + 1] = x[n] + v[n]
t = np.arange(n_steps) * dt
print(f"100 m after {t[x >= 100][0]:.2f} s")     # 100 m after 0.58 s
```

**ג.** שורה 9 מוסיפה למיקום את המהירות עצמה, במטר לשנייה, ולא את המרחק שהרץ עובר בצעד. לפי המבוא זה <span dir="ltr">`x[n + 1] = x[n] + v[n] * dt`</span>. בלי `dt`, כל צעד של 0.01 שניות נחשב כאילו נמשך שנייה שלמה. אחרי התיקון: 12.29 שניות. במודל הרץ לא מאט בסוף, ולכן הוא מהיר יותר מעומר בעמוד 1 (12.67).

```python
v = np.zeros(n_steps)
x = np.zeros(n_steps)
for n in range(n_steps - 1):                     # line 7
    v[n + 1] = v[n] + (push - v[n] / tau) * dt
    x[n + 1] = x[n] + v[n] * dt                  # line 9: the distance in one step
t = np.arange(n_steps) * dt
print(f"100 m after {t[x >= 100][0]:.2f} s")     # 100 m after 12.29 s
```

**ד.** הפונקציה היא הקוד של סעיף ג, עם הפרמטרים כארגומנטים, ובסוף המסכה של תבנית 4. עם המספרים העגולים <span dir="ltr">`x[2]`</span> הוא 2.0 בדיוק ו-<span dir="ltr">`x[3]`</span> הוא 5.2, ולכן 1.0 ו-1.5. עם דחיפה של 7.5 הרץ מגיע ל-100 מטר אחרי 11.56 שניות. גם לולאת `while`, שעוצרת כשהמיקום מגיע ל-`d`, היא פתרון טוב.

```python
def run_time(push, tau, dt, d):
    n_steps = 3000                               # enough steps to reach 100 m
    v = np.zeros(n_steps)
    x = np.zeros(n_steps)
    for n in range(n_steps - 1):
        v[n + 1] = v[n] + (push - v[n] / tau) * dt
        x[n + 1] = x[n] + v[n] * dt
    t = np.arange(n_steps) * dt
    return t[x >= d][0]

print(run_time(8.0, 1.25, 0.5, 2.0))             # 1.0
print(run_time(8.0, 1.25, 0.5, 5.0))             # 1.5
print(f"{run_time(7.0, 1.3, 0.01, 100):.2f}")    # 12.29, as in part C
print(f"{run_time(7.5, 1.3, 0.01, 100):.2f}")    # 11.56
```

## תשובות שגויות נפוצות

- **0.58:** שורה 9 לא תוקנה: המיקום גדל במהירות עצמה בכל צעד, בלי `dt`.
- **12.28:** המיקום עודכן עם המהירות החדשה, <span dir="ltr">`v[n + 1]`</span>, ולא עם <span dir="ltr">`v[n]`</span> כמו בנוסחה שבמבוא.

<p><a href="../board.html?round=model">→ חזרה ללוח התשובות</a></p>
