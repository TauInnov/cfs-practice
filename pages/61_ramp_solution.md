---
orphan: true
---

# פתרון: 2. תיבה על מדרון

<p><a href="../board.html?round=ramp">→ חזרה ללוח התשובות</a></p>

**התשובה:** 2.60 שניות, בזווית 25°.

## הנתונים

```python
import numpy as np

g = 9.81          # gravitational acceleration (m/s^2)
d = 2.0           # length of the ramp (m)
mu = 0.4          # friction coefficient between the box and the ramp, wood on wood

# friction coefficients of other surfaces (for section 4)
mu_table = {"ice": 0.05, "wood": 0.4, "rubber": 1.2, "sandpaper": 1.9}
```

## שלב אחר שלב

**1. מערך הזוויות.** `np.arange` לא כולל את הקצה העליון, ולכן חסרה 60. `np.sin` מקבל רדיאנים:

```python
angles_deg = np.arange(10, 65, 5)
angles_lin = np.linspace(10, 60, 11)
print(np.all(angles_deg == angles_lin))                  # True
print(np.sin(np.radians(np.array([0, 30, 90]))))         # [0.  0.5 1. ]
```

**2. הפונקציה.** בדיקת הנפילה החופשית עוברת, ובדיקת הרצפה נותנת <span dir="ltr">&#8288;$-0.4$</span> במקום <span dir="ltr">&#8288;$-3.92$</span>: ה-`g` כופל רק את הסינוס. בדיקה אחת שעוברת לא מספיקה.

```python
def acceleration(angles_deg, mu=mu, g=g):
    theta = np.radians(angles_deg)
    return g * (np.sin(theta) - mu * np.cos(theta))

a = acceleration(angles_deg)
```

**3. מתי התיבה מחליקה.** כש-<span dir="ltr">&#8288;$a < 0$</span>, יש שורש של מספר שלילי: NumPy מחזיר `nan` עם אזהרה, ולא עוצר.

```python
slides = a > 0
print(angles_deg[slides])                  # [25 30 35 40 45 50 55 60]
t_slide = np.sqrt(2 * d / a[slides])
i = np.where(slides)[0][0]
print(f"{angles_deg[i]} degrees: {t_slide[0]:.2f} s")   # 25 degrees: 2.60 s
```

**4. משטחים אחרים.** בנייר זכוכית התיבה לא מחליקה באף זווית, ולכן `np.where` מחזיר מערך ריק, ו-`[0]` עליו נותן `IndexError`.

```python
first_angle = {}
for surface, mu_s in mu_table.items():
    a_s = acceleration(angles_deg, mu=mu_s)
    if np.any(a_s > 0):
        first_angle[surface] = angles_deg[np.where(a_s > 0)[0][0]]
        print(f"{surface}: slides from {first_angle[surface]} degrees")
    else:
        first_angle[surface] = None
        print(f"{surface}: does not slide")
```

## תשובות שגויות נפוצות

- **1.75:** הפונקציה לא תוקנה, ונראה כאילו התיבה מחליקה כבר ב-10°.
- **nan:** הזמן חושב גם לזוויות שבהן התיבה לא מחליקה, ונלקח הראשון.

## למי שסיים

**(א)** <span dir="ltr">`np.degrees(np.arctan(mus))`</span>: בערך 2.9°, 21.8°, 50.2° ו-62.2°. בכל משטח, הזווית ב-`first_angle` היא הזווית הראשונה ב-`angles_deg` שמעל הזווית הזאת. בנייר זכוכית אין כזאת, כי 62.2° גדולה מ-60°.

**(ב)** `and` על מערכים נותן `ValueError`. כותבים <span dir="ltr">`(mus > 0.1) & (mus < 1.0)`</span>.

<p><a href="../board.html?round=ramp">→ חזרה ללוח התשובות</a></p>
