---
orphan: true
---

# פתרון: 1. האפקט הפוטואלקטרי

<p><a href="../board.html?round=photo">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`7.5`</span>, כלומר <span dir="ltr">&#8288;$7.5 \cdot 10^{14}$</span> הרץ.

## הנתונים

```python
import numpy as np

f = np.array([6.0, 7.0, 8.0, 9.0, 10.0])
V = np.array([0.45, 0.70, 1.20, 1.70, 1.95])


def linear_fit(x, y):
    """Least-squares line y = a0 + a1*x. Returns a0, a1."""
    x_dev = x - x.mean()
    y_dev = y - y.mean()
    a1 = (x_dev * y_dev).sum() / (x_dev**2).sum()
    a0 = y.mean() - a1 * x.mean()
    return a0, a1
```

## סעיף אחר סעיף

**א.** הפעולות פועלות על כל איבר של המערך, ולכן אותה שורה עובדת גם על מספר וגם על מערך.

```python
def line(f, a0, a1):
    """Stopping voltage (V) of the line a0 + a1*f."""
    return a0 + a1 * f


print(line(np.array([5.0, 10.0]), -2.0, 0.4))    # [0. 2.]
```

**ב.** ממוצע התדירויות הוא 8, והוא מוחסר מכל איבר בנפרד.

```python
print(f - f.mean())                      # [-2. -1.  0.  1.  2.]
```

**ג.** השגיאה בשורה 1. <span dir="ltr">`linear_fit`</span> מחזירה את החיתוך ואחריו את השיפוע, והפריקה לשני המשתנים היא לפי הסדר. בקוד השגוי <span dir="ltr">`a1`</span> הוא החיתוך, מינוס 2, ו-<span dir="ltr">`a0`</span> הוא השיפוע, 0.4. הקוד רץ בלי שגיאה, ומחשב את היחס ההפוך.

```python
a0, a1 = linear_fit(f, V)                # line 1, fixed
f_threshold = -a0 / a1
print(round(a0, 2), round(a1, 2))        # -2.0 0.4
print(round(f_threshold, 2))             # 5.0
```

**ד.** תחום המדידות הוא בין הערך הקטן ביותר לגדול ביותר של <span dir="ltr">`x`</span>. תדירות הסף, 5.0, נמוכה מכל התדירויות שנמדדו, ולכן היא אקסטרפולציה: היא נכונה רק אם הקו הישר מתאים גם מחוץ לתחום המדידות.

```python
def predict(x_new, x, y):
    """The fitted line at x_new, and whether x_new is in range."""
    a0, a1 = linear_fit(x, y)
    inside = x.min() <= x_new and x_new <= x.max()
    return a0 + a1 * x_new, inside


value, inside = predict(8.5, f, V)
print(round(value, 2), inside)           # 1.4 True
value, inside = predict(5.0, f, V)
print(round(value, 2), inside)           # 0.0 False
```

**הגשה.** מבודדים את <span dir="ltr">&#8288;$f$</span> מתוך <span dir="ltr">&#8288;$V = a_0 + a_1 f$</span>: ‏<span dir="ltr">&#8288;$f = (V - a_0)/a_1 = (1 + 2)/0.4 = 7.5$</span>.

```python
f_1V = (1 - a0) / a1
print(round(f_1V, 2))                    # 7.5
```

## תשובות שגויות נפוצות

- **5.0:** תדירות הסף, שבה מתח העצירה הוא 0 ולא 1.
- **2.5:** החיתוך לא נלקח בחשבון, <span dir="ltr">&#8288;$1/0.4$</span>.
- **<span dir="ltr">-1.6</span>:** הצבה של 1 בתדירות במקום במתח.

<p><a href="../board.html?round=photo">→ חזרה ללוח התשובות</a></p>
