---
orphan: true
---

# פתרון: 1. ריצת 100 מטר

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`6.0`</span> מטר לשנייה.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.array([0, 20, 40, 60, 80, 100])           # position of each mark (m)

# the time at each mark (s): one row per runner, one column per mark
t = np.array([[0.0, 4.0, 8.0, 12.0, 17.0, 22.0],     # row 0: Noa
              [0.0, 5.0, 9.0, 11.5, 14.0, 18.0],     # row 1: Omer
              [0.0, 5.0, 10.0, 14.0, 18.0, 23.0]])   # row 2: Maya
```

## סעיף אחר סעיף

**א.** מרחק חלקי זמן: <span dir="ltr">`np.diff(x)`</span> הוא 20 בכל מקטע, ו-<span dir="ltr">`np.diff(t[0])`</span> הוא <span dir="ltr">`[4. 4. 4. 5. 5.]`</span>.

```python
v_noa = np.diff(x) / np.diff(t[0])            # (A)
print(v_noa)                                  # [5. 5. 5. 4. 4.]
```

**ב.** שורה (3): לאורך השורה של כל רץ, <span dir="ltr">`axis=1`</span>, מחסרים כל סימון מהבא אחריו. שורה (1) הפוכה, שניות למטר: 0.2 במקום 5. שורה (2) מחסרת רץ מרץ, ונעצרת עם <span dir="ltr">`ValueError: operands could not be broadcast together with shapes (5,) (2,6)`</span>.

```python
v = np.diff(x) / np.diff(t, axis=1)           # line (3): runner, segment (m/s)
print(v)                                      # [[5. 5. 5. 4. 4.]
                                              #  [4. 5. 8. 8. 5.]
                                              #  [4. 4. 5. 5. 4.]]
print(v.shape)                                # (3, 5)
```

**ג.** <span dir="ltr">`t_omer`</span> הוא הזמן בכל אחד מששת הסימונים, ו-<span dir="ltr">`v[1]`</span> הוא מהירות אחת לכל אחד מחמשת המקטעים: בין כל שני סימונים סמוכים יש מקטע אחד. ל-<span dir="ltr">`plot`</span> צריך זמן אחד לכל מהירות. <span dir="ltr">`t_mid`</span>, הממוצע של ההתחלה ושל הסוף של כל מקטע, הוא באורך 5, כמו <span dir="ltr">`v[1]`</span>.

```python
t_mid = (t_omer[:-1] + t_omer[1:]) / 2        # (A)
print(t_mid)                                  # [ 2.5   7.   10.25 12.75 16.  ]
fig, ax = plt.subplots()
ax.plot(t_mid, v[1], "o-")                    # line 3, fixed
ax.set_xlabel("t (s)")
ax.set_ylabel("v (m/s)")
plt.show()
```

**ד.** <span dir="ltr">`axis=0`</span> עובר במורד כל עמודה, כלומר על פני הרצים, ולכן חמשת המספרים הם המהירות הגבוהה ביותר בכל **מקטע**. <span dir="ltr">`axis=1`</span> עובר לאורך כל שורה, כלומר על פני המקטעים, ונותן מספר אחד לכל רץ. הציר שכותבים הוא הציר שנעלם מהצורה: מ-<span dir="ltr">`(3, 5)`</span> נשאר <span dir="ltr">`(3,)`</span>.

```python
v_top = v.max(axis=1)                         # the first line, fixed
print(v_top)                                  # [5. 8. 5.]
print(v_top.mean())                           # 6.0
```

**למי שסיים.** זמן קטן יותר פירושו שהגיע קודם. עומר היה לראשונה לפני נועה בסימון של 60 מטר: 11.5 שניות מול 12. מאיה אף פעם לא לפני נועה: המסכה כולה `False`, אין איבר ראשון, ו-<span dir="ltr">`[0]`</span> נעצר עם `IndexError`. לכן כדאי לבדוק קודם עם <span dir="ltr">`np.any`</span>.

```python
ahead = t[1] < t[0]                           # (A)
print(ahead)                                  # [False False False  True  True  True]
print(x[ahead][0])                            # 60
```

## תשובות שגויות נפוצות

- **6.2:** <span dir="ltr">`axis=0`</span> לא תוקן: הממוצע של המהירות המרבית בכל מקטע.
- **8:** <span dir="ltr">`v.max()`</span> בלי `axis`: המהירות המרבית של עומר בלבד.
- **5:** <span dir="ltr">`v.mean()`</span>: הממוצע של כל המהירויות, ולא של המרביות.

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>
