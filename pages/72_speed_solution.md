---
orphan: true
---

# פתרון: 3. מהירות ליד בית ספר

<p><a href="../board.html?round=speed">→ חזרה ללוח התשובות</a></p>

**התשובה:** 24.3%: 9 מתוך 37 המכוניות שנמדדו בלי תקלה לכיוון בית הספר.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

d = 20.0          # distance between the two sensors (m)
v_limit = 50.0    # speed limit near the school (km/h)

# every car: its direction (in: toward the school, out: away from it) and the time between the sensors (s)
# "-": the second sensor missed the car. 0.00: both sensors fired at the same moment
readings = ["in,1.55", "out,1.33", "in,1.34", "out,1.21", "in,2.22", "out,1.42", "in,1.31", "out,1.23",
            "in,1.65", "out,1.56", "in,1.86", "out,1.41", "in,1.86", "out,1.63", "in,1.95", "out,1.38",
            "in,1.69", "out,1.35", "in,0.00", "out,1.39", "in,1.51", "out,1.40", "in,1.50", "out,1.17",
            "in,2.18", "out,1.16", "in,2.13", "out,1.60", "in,1.33", "out,1.19", "in,1.43", "out,1.72",
            "in,1.24", "out,1.49", "in,1.39", "out,1.39", "in,1.93", "out,-", "in,1.38", "out,1.56",
            "in,1.50", "out,1.49", "in,1.59", "out,1.35", "in,1.86", "out,1.48", "in,1.64", "out,1.47",
            "in,1.67", "out,1.26", "in,1.45", "out,1.22", "in,0.00", "out,1.37", "in,1.33", "out,1.36",
            "in,1.85", "out,1.36", "in,1.53", "out,1.44", "in,-", "out,1.45", "in,1.88", "out,1.56",
            "in,1.98", "out,1.26", "in,1.42", "out,1.37", "in,1.52", "out,1.38", "in,1.68", "out,1.33",
            "in,1.55", "out,1.28", "in,1.82", "out,1.16", "in,1.58", "out,1.41", "in,1.80", "out,1.43"]
with open("cars.txt", "w") as f:
    f.write("direction,t_s\n")
    for row in readings:
        f.write(row + "\n")
```

## שלב אחר שלב

**1. מקובץ למהירויות.** הקריאה נעצרת ב-`ValueError` על השורה <span dir="ltr">`out,-`</span>: אי אפשר להמיר `"-"` ל-`float`. אחרי הדילוג נשארות 39 מכוניות בכל כיוון. בשתי מכוניות לכיוון בית הספר הזמן 0, והחילוק בו נותן `inf`, עם אזהרה בלבד. נשארות 37.

```python
def read_cars(path):
    data = {"in": [], "out": []}
    with open(path, "r") as f:
        f.readline()
        for line in f:
            direction, t = line.strip().split(",")
            if t != "-":
                data[direction].append(float(t))
    return data

def speed_kmh(t_s, d=d):
    return d / t_s * 3.6

data = read_cars("cars.txt")
t_in = np.array(data["in"])
t_out = np.array(data["out"])
print(speed_kmh(t_in))                     # two values are inf, with a warning
v_in = speed_kmh(t_in[t_in > 0])
v_out = speed_kmh(t_out[t_out > 0])
print(len(v_in), len(v_out))                # 37 39
```

**2. השוואה.** בלי `bins` משותף, כל היסטוגרמה בוחרת תאים משלה, ברוחב אחר ובמקום אחר, ולכן אי אפשר להשוות בין העמודות. השנייה גם מסתירה את הראשונה.

```python
edges = np.arange(20, 81, 10)
print(np.all((v_in >= 20) & (v_in <= 80)), np.all((v_out >= 20) & (v_out <= 80)))   # True True

fig, ax = plt.subplots()
counts_in, e, b = ax.hist(v_in, bins=edges, alpha=0.5, label="toward the school")
counts_out, e, b = ax.hist(v_out, bins=edges, alpha=0.5, label="away from the school")
top = max(max(counts_in), max(counts_out))
ax.plot([v_limit, v_limit], [0, top], color="black", linestyle="--")
ax.set_xticks(edges)
ax.set_xlabel("Speed (km/h)")
ax.set_ylabel("Number of cars")
ax.legend()
plt.show()
```

**3. צפיפות ושטח.** עם <span dir="ltr">`density=True`</span> הגבהים הם צפיפות, ביחידות של 1/(km/h).

```python
fig, ax = plt.subplots()
counts, edges, bars = ax.hist(v_in, bins=edges, density=True)
ax.set_xlabel("Speed (km/h)")
ax.set_ylabel("Probability density (1/(km/h))")
plt.show()

width = edges[1] - edges[0]
print(round((counts * width).sum(), 9) == 1)                # True
from_hist = 100 * (counts[edges[:-1] >= v_limit] * width).sum()
from_data = 100 * (v_in > v_limit).sum() / len(v_in)
print(f"from the histogram: {from_hist:.1f}%, from the data: {from_data:.1f}%")   # 24.3% 24.3%
```

## תשובות שגויות נפוצות

- **28.2:** שתי המכוניות עם זמן 0 נשארו, עם מהירות `inf`, שגדולה מ-50.
- **22.5:** החלוקה הייתה ב-40, כל השורות, ולא ב-37 המדידות התקינות.

## למי שסיים

**(א)** 55 לא נמצא על גבול של תא, אלא באמצע התא שבין 50 ל-60. ההיסטוגרמה לא יודעת אילו מהמהירויות בתא הזה גבוהות מ-55, ולכן החישוב ממנה כבר לא מדויק. המסכה על `v_in` עדיין מדויקת.

**(ב)**

```python
fig, axs = plt.subplots(1, 2, figsize=(10, 4), sharey=True)
counts_in, e, b = axs[0].hist(v_in, bins=edges)
counts_out, e, b = axs[1].hist(v_out, bins=edges)
axs[0].set_title("Toward the school")
axs[1].set_title("Away from the school")
axs[0].plot([v_limit, v_limit], [0, max(counts_in)], color="black", linestyle="--")
axs[1].plot([v_limit, v_limit], [0, max(counts_out)], color="black", linestyle="--")
for ax in axs:
    ax.set_xlabel("Speed (km/h)")
axs[0].set_ylabel("Number of cars")
fig.savefig("speeds.pdf", bbox_inches="tight")
plt.show()
```

<p><a href="../board.html?round=speed">→ חזרה ללוח התשובות</a></p>
