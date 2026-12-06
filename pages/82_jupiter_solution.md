---
orphan: true
---

# פתרון: 3. הירחים של צדק

<p><a href="../board.html?round=jupiter">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">&#8288;$M \approx 1.90 \times 10^{27}$</span> ק"ג.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import constants

pi = 3.141592653589793
names = ["Io", "Europa", "Ganymede", "Callisto"]
T_days = np.array([1.769, 3.551, 7.155, 16.689])    # orbital period of every moon (days)
R_J = 7.1492e7                                      # radius of Jupiter (m)

# x: distance of every moon from the centre of Jupiter, in Jupiter radii (east > 0)
# one row per moon, one column per night (30 nights)
x = np.array([
     [  5.9,  -5.3,   3.8,  -1.8,  -0.7,   2.9,  -4.8,   5.7,  -5.8,   4.9,  -3.3,   1.0,   1.4,  -3.6,   5.2,
       -5.8,   5.6,  -4.4,   2.5,  -0.1,  -2.2,   4.2,  -5.5,   5.9,  -5.3,   3.9,  -1.8,  -0.7,   3.0,  -4.8],
     [  6.6,   5.3,  -8.7,  -1.9,   9.4,  -1.8,  -8.6,   5.3,   6.6,  -7.9,  -3.5,   9.2,  -0.1,  -9.2,   3.7,
        7.7,  -6.9,  -5.0,   8.7,   1.6,  -9.4,   2.1,   8.5,  -5.5,  -6.4,   8.0,   3.2,  -9.2,   0.5,   9.1],
     [-12.8,  -2.2,  10.0,  15.0,   9.1,  -3.4, -13.4, -13.7,  -4.1,   8.4,  14.9,  10.6,  -1.4, -12.4, -14.5,
       -6.0,   6.6,  14.6,  11.9,   0.6, -11.0, -14.8,  -7.8,   4.8,  14.0,  13.0,   2.7,  -9.7, -15.0,  -9.4],
     [ 16.6,   8.0,  -1.7, -11.3, -19.3, -24.6, -26.3, -24.5, -19.2, -11.2,  -1.6,   8.1,  16.8,  23.1,  26.1,
       25.5,  21.4,  14.1,   5.0,  -4.8, -14.0, -21.2, -25.5, -26.1, -23.2, -16.9,  -8.3,   1.5,  10.9,  19.1]])
nights = np.arange(30)
```

## שלב אחר שלב

**1. מה יש בטבלה.** הצורה היא <span dir="ltr">`(4, 30)`</span>: ציר 0 הוא הירח, וציר 1 הוא הלילה. <span dir="ltr">`x[3]`</span> הוא 30 המיקומים של קליסטו, ו-<span dir="ltr">`x[:, 3]`</span> הוא המיקומים של ארבעת הירחים בלילה הרביעי. הממוצעים קטנים, כי כל ירח נמצא חצי מהזמן ממזרח וחצי ממערב. לכן הממוצע לא אומר כלום על גודל המסלול. מה שעוזר הוא המרחק הגדול ביותר, <span dir="ltr">&#8288;$|x|$</span> המקסימלי.

**2. מלולאה לשורה אחת.**

```python
a_RJ = abs(x).max(axis=1)            # [ 5.9  9.4 15.  26.3]
east_night = x.argmax(axis=1)        # [ 0  4  3 14]
hidden = (abs(x) < 1).sum(axis=1)    # [3 2 1 0]
print(np.all(a_RJ == np.array(a_list)))
print(np.all(east_night == np.array(east_list)))
print(np.all(hidden == np.array(hidden_list)))
```

**3. מנוסחה לפונקציה.** בחמשת הלילות הראשונים קליסטו לא הגיע למרחק הגדול ביותר שלו: זמן ההקפה שלו כמעט 17 יום. לכן <span dir="ltr">&#8288;$a$</span> שלו יוצא 19.3 במקום 26.3, והמסה יוצאת קטנה בערך פי 2.5. כדי למדוד רדיוס מסלול צריך לצפות לפחות חצי הקפה.

```python
def central_mass(a_m, T_s):
    return 4 * pi**2 * a_m**3 / (constants.G * T_s**2)

print(central_mass(384400e3, 27.32 * 24 * 3600))    # about 6.0e24

M = central_mass(a_RJ * R_J, T_days * 24 * 3600)
print(M)                                             # all about 1.9e27

a_short = abs(x[:, :5]).max(axis=1)
print(a_short)                                       # [ 5.9  9.4 15.  19.3]
print(central_mass(a_short * R_J, T_days * 24 * 3600))
```

**4. תיקון קוד.** בגרף, לכל ארבעת הקווים יש אותה תווית, Io. המסה שהודפסה היא כ-<span dir="ltr">&#8288;$7 \times 10^{30}$</span> ק"ג, יותר ממסת השמש: <span dir="ltr">`24 * 60`</span> הוא מספר **הדקות** ביום, לא השניות.

```python
for i in range(len(names)):
    ax.plot(nights, x[i], "o-", label=names[i])
...
T_s = T_days * 24 * 60 * 60
M = central_mass(a_m, T_s)
print(f"M = {M.mean() / 1e27:.2f} x 10^27 kg")     # M = 1.90 x 10^27 kg
```

## תשובות שגויות נפוצות

- **6846:** הזמן הומר לדקות ולא לשניות.
- **1.62:** רק חמשת הלילות הראשונים.
- **1.89:** <span dir="ltr">`x.max(axis=1)`</span> בלי `abs`: רק המרחק הגדול ביותר מזרחה, ולא בשני הכיוונים.

## למי שסיים

**(א)**

```python
k = T_days**2 / a_RJ**3
print(np.all(abs(k - k.mean()) / k.mean() < 0.02))   # True
```

**(ב)**

```python
all_east = (x > 0).sum(axis=0) == 4
print(nights[all_east])
```

<p><a href="../board.html?round=jupiter">→ חזרה ללוח התשובות</a></p>
