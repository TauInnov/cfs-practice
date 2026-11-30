---
orphan: true
---

# פתרון: 3. זמן תגובה עם סרגל

<p><a href="../board.html?round=ruler">→ חזרה ללוח התשובות</a></p>

**התשובה:** 86.8%: 33 מתוך 38 הניסויים התקינים ביד ימין.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

g = 9.81          # gravitational acceleration (m/s^2)

# every trial: the hand (R or L) and how far the ruler fell before it was caught (cm)
# "-": the ruler fell through the hand. 0.0: the hand closed before the ruler was released
trials = ["R,13.7", "L,27.3", "R,11.9", "L,25.0", "R,15.8", "L,13.5", "R,18.5", "L,22.9",
          "R,21.6", "L,16.9", "R,17.2", "L,21.8", "R,14.7", "L,21.8", "R,0.0", "L,13.6",
          "R,19.9", "L,20.6", "R,23.9", "L,20.5", "R,17.9", "L,26.2", "R,12.2", "L,16.6",
          "R,13.2", "L,25.1", "R,23.8", "L,16.9", "R,17.6", "L,20.2", "R,10.6", "L,18.0",
          "R,16.5", "L,28.7", "R,12.5", "L,24.3", "R,14.4", "L,-", "R,14.9", "L,24.6",
          "R,14.1", "L,25.6", "R,19.1", "L,25.6", "R,16.5", "L,19.0", "R,0.0", "L,21.3",
          "R,18.5", "L,28.2", "R,20.3", "L,19.9", "R,10.9", "L,22.5", "R,15.8", "L,21.5",
          "R,13.1", "L,24.5", "R,16.1", "L,20.0", "R,12.0", "L,20.9", "R,16.9", "L,22.7",
          "R,16.6", "L,22.1", "R,15.6", "L,17.9", "R,12.9", "L,25.9", "R,15.2", "L,16.1",
          "R,12.7", "L,16.5", "R,11.8", "L,16.2", "R,17.7", "L,26.2", "R,12.7", "L,20.0"]
with open("ruler.txt", "w") as f:
    f.write("hand,d_cm\n")
    for trial in trials:
        f.write(trial + "\n")
```

## שלב אחר שלב

**1. מקובץ לזמנים.** הקריאה נעצרת ב-`ValueError` על השורה <span dir="ltr">`L,-`</span>: אי אפשר להמיר `"-"` ל-`float`. אחרי הדילוג נשארים 40 ניסויים ביד ימין ו-39 ביד שמאל. ביד ימין יש שני ניסויים עם <span dir="ltr">&#8288;$d = 0$</span>, ולכן נשארים 38.

```python
def read_ruler(path):
    data = {"R": [], "L": []}
    with open(path, "r") as f:
        f.readline()
        for line in f:
            hand, d = line.strip().split(",")
            if d != "-":
                data[hand].append(float(d))
    return data

def reaction_ms(d_cm, g=g):
    return np.sqrt(2 * d_cm / 100 / g) * 1000

data = read_ruler("ruler.txt")
t_R = reaction_ms(np.array(data["R"]))
t_L = reaction_ms(np.array(data["L"]))
t_R = t_R[t_R > 0]
t_L = t_L[t_L > 0]
print(len(t_R), len(t_L))          # 38 39
```

**2. השוואה.** בלי `bins` משותף, כל היסטוגרמה בוחרת תאים משלה, ברוחב אחר ובמקום אחר, ולכן אי אפשר להשוות בין העמודות. השנייה גם מסתירה את הראשונה.

```python
edges = np.arange(140, 261, 20)
print(np.all((t_R >= 140) & (t_R <= 260)), np.all((t_L >= 140) & (t_L <= 260)))   # True True

fig, ax = plt.subplots()
ax.hist(t_R, bins=edges, alpha=0.5, label="right hand")
ax.hist(t_L, bins=edges, alpha=0.5, label="left hand")
ax.axvline(200, color="black", linestyle="--")
ax.set_xticks(edges)
ax.set_xlabel("Reaction time (ms)")
ax.set_ylabel("Number of trials")
ax.legend()
plt.show()
```

**3. צפיפות ושטח.** עם <span dir="ltr">`density=True`</span> הגבהים הם צפיפות, ביחידות של 1/ms.

```python
fig, ax = plt.subplots()
counts, edges, bars = ax.hist(t_R, bins=edges, density=True)
ax.set_xlabel("Reaction time (ms)")
ax.set_ylabel("Probability density (1/ms)")
plt.show()

width = edges[1] - edges[0]
print(abs((counts * width).sum() - 1) < 1e-12)              # True
from_hist = 100 * (counts[edges[:-1] < 200] * width).sum()
from_data = 100 * (t_R < 200).sum() / len(t_R)
print(f"from the histogram: {from_hist:.1f}%, from the data: {from_data:.1f}%")   # 86.8% 86.8%
```

## תשובות שגויות נפוצות

- **87.5:** שני הניסויים שבהם היד נסגרה מוקדם נשארו, עם זמן 0.
- **82.5:** החלוקה הייתה ב-40, כל הניסויים, ולא ב-38 התקינים.

## למי שסיים

**(א)** 190 לא נמצא על גבול של תא, אלא באמצע התא שבין 180 ל-200. ההיסטוגרמה לא יודעת אילו מהזמנים בתא הזה קצרים מ-190, ולכן החישוב ממנה כבר לא מדויק. המסכה על `t_R` עדיין מדויקת.

**(ב)**

```python
fig, axs = plt.subplots(1, 2, figsize=(10, 4), sharey=True)
axs[0].hist(t_R, bins=edges)
axs[1].hist(t_L, bins=edges)
axs[0].set_title("Right hand")
axs[1].set_title("Left hand")
for ax in axs:
    ax.set_xlabel("Reaction time (ms)")
axs[0].set_ylabel("Number of trials")
fig.savefig("reaction.pdf", bbox_inches="tight")
plt.show()
```

<p><a href="../board.html?round=ruler">→ חזרה ללוח התשובות</a></p>
