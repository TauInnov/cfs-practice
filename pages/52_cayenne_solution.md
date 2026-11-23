---
orphan: true
---

# פתרון: 3. מטוטלת בפריז ובקאיין

<p><a href="../board.html?round=cayenne">→ חזרה ללוח התשובות</a></p>

**התשובה: כ-3.2 מילימטר.** לפי כל המדידות, <span dir="ltr">&#8288;$g$</span> בפריז הוא כ-9.811 ובקאיין כ-9.780 מטר לשנייה בריבוע. מטוטלת השניות בפריז ארוכה כ-994.10 מ"מ, ובקאיין כ-990.90 מ"מ.

## הנתונים

הפרמטרים והפונקציה מתא הנתונים בעמוד, שעליהם מבוססות כל השורות בהמשך:

<div dir="ltr" style="text-align: left">

```python
pi = 3.141592653589793
n = 20            # each time in the file is for 20 full swings

# the measurements, one line each: city, length of the pendulum (cm), time of 20 full swings (s)
with open("pendulum.txt", "w") as f:
    f.write("Paris,50.0,28.37\n")
    f.write("Paris,75.0,34.74\n")
    f.write("Paris,100.0,40.12\n")
    f.write("Cayenne,50.0,28.39\n")
    f.write("Cayenne,75.0,34.80\n")
    f.write("Cayenne,100.0,40.20\n")


# the function as it was given to you:
# a dict from each city to a list of all its measurements, each measurement a tuple (L_cm, t_s)
def read_trials(path):
    trials = {}
    with open(path, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            trials[parts[0]] = (float(parts[1]), float(parts[2]))
    return trials
```

</div>

## שלב אחר שלב

הסעיפים כאן זהים לסעיפי העמוד.

**1. קבצים: הוספה וקריאה.**

<div dir="ltr" style="text-align: left">

```python
with open("pendulum.txt", "r") as f:
    lines = f.readlines()
print(len(lines))                       # 6
print([lines[-1]])                      # ['Cayenne,100.0,40.20\n']: every line ends with "\n"

city, L_cm, t = "Cayenne", 25.0, 20.10
with open("pendulum.txt", "a") as f:
    f.write(f"{city},{L_cm},{t}\n")

with open("pendulum.txt", "r") as f:
    len(f.readlines()) == 7             # True
```

</div>

במצב `"w"` הקובץ היה נמחק, ובו הייתה נשארת רק המדידה החדשה. הרצה נוספת של (ב) במצב `"a"` הייתה מוסיפה את אותה מדידה פעם שנייה.

**2. מילונים: המדידות לפי עיר.**

<div dir="ltr" style="text-align: left">

```python
trials = read_trials("pendulum.txt")
print(trials)                           # {'Paris': (100.0, 40.12), 'Cayenne': (25.0, 20.1)}
print(len(trials["Cayenne"]))           # 2
```

</div>

לכל מפתח במילון יש ערך אחד. השמה למפתח שכבר קיים **מחליפה** את הערך שלו, ולכן נשארה רק המדידה האחרונה של כל עיר. המספר 2 הוא האורך של **tuple אחד**: שני המספרים של מדידה אחת, ולא מספר המדידות. התיקון:

<div dir="ltr" style="text-align: left">

```python
def read_trials(path):
    trials = {}
    with open(path, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            city = parts[0]
            if city not in trials:
                trials[city] = []
            trials[city].append((float(parts[1]), float(parts[2])))
    return trials

trials = read_trials("pendulum.txt")
len(trials["Paris"]) == 3                   # True
trials["Cayenne"][-1] == (25.0, 20.1)       # True

counts = {}
with open("pendulum.txt", "r") as f:
    for line in f:
        city = line.split(",")[0]
        counts[city] = counts.get(city, 0) + 1
print(counts)                               # {'Paris': 3, 'Cayenne': 4}
print(counts.get("London", 0))              # 0
```

</div>

`counts.get(city, 0)` מחזיר 0 לעיר שעוד אין לה מפתח, ולכן אין צורך לבדוק קודם אם היא במילון.

**3. tuples: מנוסחה לפונקציה.**

<div dir="ltr" style="text-align: left">

```python
def g_pendulum(L_cm, t, n=n):
    T = t / n
    L = L_cm / 100
    return 4 * pi**2 * L / T**2

abs(g_pendulum(24.85, 20.0) - 9.81) < 0.01      # True


def city_stats(measurements):
    gs = [g_pendulum(L_cm, t) for L_cm, t in measurements]
    return sum(gs) / len(gs), max(gs) - min(gs)

stats = {}
for city, measurements in trials.items():
    stats[city] = city_stats(measurements)
print(stats)                # {'Paris': (9.8114..., 0.0034...), 'Cayenne': (9.7798..., 0.0246...)}
```

</div>

בלי ההמרה למטרים, <span dir="ltr">&#8288;$g$</span> גדול פי 100. בלי החלוקה ב-`n` הוא קטן פי 400, כי <span dir="ltr">&#8288;$T$</span> מופיע בריבוע.

**4. f-strings ובדיקת התנאי.**

<div dir="ltr" style="text-align: left">

```python
for city, values in stats.items():
    g_mean, s = values
    print(f"{city}: g = {g_mean:.4f} m/s^2, spread = {s:.2e} m/s^2")
# Paris: g = 9.8114 m/s^2, spread = 3.40e-03 m/s^2
# Cayenne: g = 9.7798 m/s^2, spread = 2.46e-02 m/s^2

g_P, s_P = stats["Paris"]
g_C, s_C = stats["Cayenne"]
delta_g = g_P - g_C                                 # about 0.0316
delta_g > s_P and delta_g > s_C                     # True
print(f"{delta_g / max(s_P, s_C):.2f}")             # 1.29
```

</div>

אי השוויון מתקיים: ההבדל גדול בכ-30% מהפיזור בקאיין. ההבדל בין הערים קטן מאוד, כ-0.3% מ-<span dir="ltr">&#8288;$g$</span>, ולכן משתמשים בממוצע של כמה מדידות ובודקים אותו מול הפיזור.

**5. קריאת קוד, וכתיבה לקובץ.** הפונקציה מחזירה tuple: האורך במטרים, ואותו אורך במילימטרים. בלי `T` היא משתמשת בברירת המחדל, 2 שניות: זמן המחזור של מטוטלת שניות.

<div dir="ltr" style="text-align: left">

```python
pendulum_length(pi**2)                  # (1.0, 1000.0): with g = pi**2, the seconds pendulum is exactly 1 m

with open("seconds_pendulum.txt", "w") as f:
    for city, values in stats.items():
        L_m, L_mm = pendulum_length(values[0])
        f.write(f"{city},{L_mm:.2f}\n")

lengths = {}
with open("seconds_pendulum.txt", "r") as f:
    for line in f:
        city, L_mm = line.strip().split(",")
        lengths[city] = float(L_mm)
print(lengths)                          # {'Paris': 994.1, 'Cayenne': 990.9}
shorter_mm = round(lengths["Paris"] - lengths["Cayenne"], 1)    # 3.2
```

</div>

## מה עומד מאחורי זה

כשלכל מפתח יש כמה ערכים, הערך במילון צריך להיות **רשימה**: יוצרים אותה בפעם הראשונה שהמפתח מופיע, ומוסיפים לה בכל פעם. השמה רגילה דורסת את הערך הקודם בשקט, בלי שגיאה. לספירה בלבד, `.get` עם ערך ברירת מחדל חוסך את הבדיקה.

פונקציה שמחזירה כמה תוצאות שקשורות זו לזו, כמו ממוצע ופיזור, מחזירה tuple, ואותו אפשר לשמור כערך במילון ולפרק כשצריך. במצב `"a"` מוסיפים לקובץ קיים; במצב `"w"` מתחילים קובץ חדש.

## תשובות שגויות נפוצות

- **2.9:** בלי המדידה החדשה מסעיף 1.
- **4.0:** הפונקציה `read_trials` בלי תיקון: רק המדידה האחרונה של כל עיר (סעיף 2).
- **-3.2:** החיסור בסדר ההפוך, קאיין פחות פריז.
- **0.0:** ההבדל במטרים, מעוגל לספרה אחת.

## למי שסיים

<div dir="ltr" style="text-align: left">

```python
T_C = 2 * pi * ((lengths["Paris"] / 1000) / g_C) ** 0.5     # about 2.0032 s
lag = 86400 - 86400 / T_C * 2                               # about 139 s
print(f"{int(lag // 60)} min {lag % 60:.0f} s")             # 2 min 19 s

data = {"Paris": [(50.0, 28.37)]}
paris = data["Paris"]
paris.append((75.0, 34.74))
print(len(data["Paris"]))               # 2
```

</div>

השעון של פריז מפגר בקאיין בכשתי דקות ביום, קרוב למה שמצא רישה. ב-(ב), `paris` ו-`data["Paris"]` הם שני שמות לאותה רשימה בזיכרון, ולכן `append` דרך אחד מהם משנה את הרשימה שבמילון.

<p><a href="../board.html?round=cayenne">→ חזרה ללוח התשובות</a></p>
