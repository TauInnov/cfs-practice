---
orphan: true
---

# פתרון: 1. ריצת 100 מטר

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`8.02`</span> מטר לשנייה.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

names = ["Noa", "Ido", "Maya", "Omer", "Shira"]
x = np.array([0, 20, 40, 60, 80, 100])      # position of each mark on the track (m)

# the time each runner crossed each mark (s): one row per runner, one column per mark
t = np.array([[0.0, 3.49, 6.16, 8.88, 11.73, 14.77],
              [0.0, 3.56, 5.99, 8.38, 10.85, 13.39],
              [0.0, 3.85, 6.66, 9.58, 12.76, 16.11],
              [0.0, 3.46, 5.82, 8.06, 10.35, 12.67],
              [0.0, 3.97, 6.54, 8.98, 11.47, 14.06]])
```

## שלב אחר שלב

**1. מה מודפס.** הצורה היא <span dir="ltr">`(5, 6)`</span>: ציר 0 הוא הרץ, וציר 1 הוא הסימון. <span dir="ltr">`t[3]`</span> הוא כל הזמנים של עומר, ו-<span dir="ltr">`t[:, 3]`</span> הוא הזמנים של כל הרצים בסימון של 60 מטר. ל-<span dir="ltr">`np.diff(x)`</span> יש 5 ערכים, כי 6 סימונים תוחמים 5 מקטעים. `v_noa` יצא בערך 0.15: רצה לא מתקדמת בקצב כזה. המונה והמכנה הפוכים, ומה שהודפס הוא שניות למטר.

```python
print(t[3])           # [ 0.    3.46  5.82  8.06 10.35 12.67]: all the marks of Omer
print(t[:, 3])        # [8.88 8.38 9.58 8.06 8.98]: every runner at 60 m
v_noa = np.diff(x) / np.diff(t[0])
print(v_noa)          # [5.73065903 7.4906367  7.35294118 7.01754386 6.57894737]
```

**2. מלולאה לשורה אחת.** <span dir="ltr">`np.diff(t, axis=1)`</span> נותן את הזמן של כל רץ בכל מקטע, ו-<span dir="ltr">`np.diff(x)`</span> מתאים לכל השורות. שירה מזנקת לאט יותר, ובסימון של 60 מטר היא עדיין מאחורי נועה, אבל בסימון של 80 מטר היא כבר לפניה.

```python
v = np.diff(x) / np.diff(t, axis=1)          # shape (5, 5): runner, segment (m/s)
t_mid = (t[:, :-1] + t[:, 1:]) / 2           # the middle time of every segment (s)
print(np.all(abs(v - np.array(v_list)) < 1e-12))          # True
print(np.all(abs(t_mid - np.array(mid_list)) < 1e-12))    # True
print(x[t[4] < t[0]][0])                                  # 80
```

**3. מנוסחה לפונקציה.** הפונקציה פועלת באותה דרך על מספרים ועל מערכים. `a` בצורה <span dir="ltr">`(5, 4)`</span>: חמישה מקטעים נותנים ארבעה זוגות סמוכים, עוד ערך אחד פחות. כולם מאיצים בהתחלה ומאטים בסוף. לתלמידה שרצה מקטע אחד יש מהירות אחת, ולכן אין אף זוג מקטעים והתאוצה היא מערך ריק. כדי לחשב תאוצה צריך לפחות שלושה סימונים.

```python
def accel(v1, t1, v2, t2):
    return (v2 - v1) / (t2 - t1)

print(accel(1.0, 0.5, 3.0, 1.5))                               # 2.0
a = accel(v[:, :-1], t_mid[:, :-1], v[:, 1:], t_mid[:, 1:])
print(a.shape)                                                 # (5, 4)
print((a < 0).sum(axis=1))                                     # [3 2 3 2 2]

t_short = np.array([0.0, 3.9])
v_short = np.diff(x[:2]) / np.diff(t_short)
m_short = (t_short[:-1] + t_short[1:]) / 2
print(v_short, m_short)                                        # [5.12820513] [1.95]
print(accel(v_short[:-1], m_short[:-1], v_short[1:], m_short[1:]))   # []
```

**4. תיקון קוד.** הטעות הראשונה: הנקודות מצוירות מול <span dir="ltr">`t[i, :-1]`</span>, הזמן בתחילת כל מקטע. האורכים מתאימים ואין שגיאה, אבל כל נקודה זזה חצי מקטע אחורה, ובגרף כל רץ נע כבר ב-0 שניות במהירות של 5 עד 6 מטר לשנייה. המהירות של מקטע שייכת לאמצע שלו, <span dir="ltr">`t_mid[i]`</span>. הטעות השנייה: `v` בצורה <span dir="ltr">`(5, 5)`</span>, ולכן <span dir="ltr">`axis=0`</span> רץ בלי שגיאה. הוא נותן את המהירות המרבית בכל **מקטע**, <span dir="ltr">`[5.78 8.47 8.93 8.73 8.62]`</span>, ולא של כל רץ: לנועה צריך לצאת 7.49.

```python
v_top = v.max(axis=1)                # the top speed of every runner (m/s)

fig, ax = plt.subplots()
for i in range(len(names)):
    ax.plot(t_mid[i], v[i], "o-", label=names[i])
ax.axhline(v_top.mean(), color="gray", linestyle="--", label="mean top speed")
ax.set_xlabel("t (s)")
ax.set_ylabel("v (m/s)")
ax.legend()
plt.show()
print(v_top)                                         # [7.4906367  8.36820084 7.11743772 8.92857143 8.19672131]
print(f"mean top speed = {v_top.mean():.2f} m/s")    # mean top speed = 8.02 m/s
```

## תשובות שגויות נפוצות

- **8.11:** <span dir="ltr">`axis=0`</span> לא תוקן.
- **8.93:** <span dir="ltr">`v.max()`</span> בלי `axis`: המהירות של הרץ המהיר ביותר, ולא הממוצע.
- **7.24:** <span dir="ltr">`v.mean()`</span>: הממוצע של כל המהירויות בכל המקטעים, ולא של המרביות.
- **7.09:** המהירות הממוצעת על כל המרוץ, <span dir="ltr">`100 / t[:, -1]`</span>, ולא המרבית.

## למי שסיים

**(א)**

```python
t_new = np.array([0.0, 3.66, 6.20, 8.66, 11.17, 13.80])
t6 = np.concatenate([t, t_new[None, :]])           # shape (6, 6)
v6 = np.diff(x) / np.diff(t6, axis=1)
print(f"{v6.max(axis=1).mean():.2f}")              # 8.04
```

**(ב)** מודפסים 25 מספרים ולא 5. <span dir="ltr">`t_mid[order]`</span> בוחר **שורות** שלמות של `t_mid`, שורה לכל ערך של `order`. צריך ערך אחד מכל שורה, <span dir="ltr">`t_mid[i, order[i]]`</span>, ובשבוע הזה עושים את זה בלולאה.

```python
for i in range(len(names)):
    print(names[i], f"{t_mid[i, order[i]]:.3f}")   # Noa 4.825, Ido 7.185, Maya 5.255, Omer 6.940, Shira 7.760
```

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>
