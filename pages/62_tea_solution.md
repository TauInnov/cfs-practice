---
orphan: true
---

# פתרון: 3. כוס תה מתקררת

<p><a href="../board.html?round=tea">→ חזרה ללוח התשובות</a></p>

**התשובה:** 360 שניות.

## הנתונים

```python
import numpy as np

T0 = 90.0         # temperature of the tea at t = 0 (C)
T_env = 22.0      # temperature of the room (C)
tau = 600.0       # cooling time constant (s)

# the sensor's file: a header line, then time (s) and temperature (C); -999 means the sensor got stuck
readings = [89.8, 86.5, 83.7, -999, 77.5, 75.0, 72.4, 69.7, -999, 65.2, 63.1,
            61.2, 59.3, 57.6, 55.9, 54.4, 52.5, 51.2, 49.7, 48.2, 46.7]
with open("tea.txt", "w") as f:
    f.write("t_s,T_C\n")
    for i in range(len(readings)):
        f.write(f"{i * 30},{readings[i]}\n")


# read the file into two lists: times (s) and temperatures (C)
def read_tea(path):
    times, temps = [], []
    with open(path, "r") as f:
        f.readline()                       # skip the header line
        for line in f:
            t, T = line.strip().split(",")
            times.append(float(t))
            temps.append(float(T))
    return times, temps
```

## שלב אחר שלב

**1. מקובץ למערך.**

```python
t_raw = np.array(times)
T_raw = np.array(temps)
print((T_raw == -999).sum())        # 2
good = T_raw != -999
t_clean = t_raw[good]
T_clean = T_raw[good]
```

**2. עותק או תצוגה.** <span dir="ltr">`T_raw[:]`</span> הוא תצוגה של אותו מערך, ולכן החיסור משנה גם את `T_raw`. אחרי התיקון רק `T_above` משתנה:

```python
T_above = T_raw.copy()
T_above -= T_env
```

עם <span dir="ltr">`T_above = T_clean`</span> אין בכלל מערך חדש: שני השמות מצביעים על אותו מערך, כמו ברשימות בשבוע 5, ולכן `T_clean` משתנה. אחרי הבדיקה הריצו שוב את סעיף 1.

**3. המודל.** `math.exp` מקבל מספר אחד, ועל מערך נותן `TypeError`. אחרי התיקון, הבדיקה של זמן ארוך נותנת מספר עצום במקום 22: חסר מינוס במעריך.

```python
def tea_model(t, T0=T0, T_env=T_env, tau=tau):
    return T_env + (T0 - T_env) * np.exp(-t / tau)

print(tea_model(np.array([0.0, 1e5])))              # [90. 22.]
print(np.abs(tea_model(t_clean) - T_clean).max())   # about 0.3: the model fits
```

**4. התשובה.** הלולאה מחזירה 90: המדידה התקועה, −999, קטנה מ-60.

```python
t_ready = t_clean[T_clean <= 60][0]
print(f"measured: {t_ready:.0f} s, the model there: {tea_model(t_ready):.1f} C")   # 360 s, 59.3 C
```

## תשובות שגויות נפוצות

- **90:** נלקחו גם המדידות התקועות.
- **330:** נבחרה המדידה האחרונה מעל 60°C, ולא הראשונה מתחת.

## למי שסיים

**(א)** עם <span dir="ltr">`t_fine = np.linspace(0, 600, 601)`</span>, הרגע הראשון הוא <span dir="ltr">`t_fine[tea_model(t_fine) <= 60][0]`</span>, 350 שניות. החיישן מודד רק כל 30 שניות, ולכן הוא רואה את הירידה רק במדידה הבאה, ב-360.

**(ב)**

```python
with open("tea_clean.txt", "w") as f:
    f.write("t_s,T_C\n")
    for i in range(len(t_clean)):
        f.write(f"{t_clean[i]:.0f},{T_clean[i]}\n")
times2, temps2 = read_tea("tea_clean.txt")
print(len(times2) == 19)   # True
```

<p><a href="../board.html?round=tea">→ חזרה ללוח התשובות</a></p>
