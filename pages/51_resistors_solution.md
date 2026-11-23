---
orphan: true
---

# פתרון: 2. נגד לנורית LED

<p><a href="../board.html?round=resistors">→ חזרה ללוח התשובות</a></p>

**התשובה: כ-12.3 מיליאמפר**, עם נגד E (1800 אוהם, 0.5 וואט). נגדים קטנים ממנו לא בטוחים: A שורף את הנורית, ו-B ו-G מתחממים יותר מדי.

## הנתונים

הפרמטרים והפונקציה מתא הנתונים בעמוד, שעליהם מבוססות כל השורות בהמשך:

<div dir="ltr" style="text-align: left">

```python
V = 24.0          # battery voltage (V)
V_LED = 1.8       # voltage on the LED while it shines (V)
I_max = 0.020     # the largest current the LED can take (A)

# the digit of each color in the color code
color_digit = {"black": 0, "brown": 1, "red": 2, "orange": 3, "yellow": 4,
               "green": 5, "blue": 6, "violet": 7, "gray": 8, "white": 9}

# the kit, from two suppliers: one line per resistor: its letter, the colors of its three bands, and its P_max (W)
with open("kit.txt", "w") as f:
    f.write("A, brown, black, red, 0.5\n")
    f.write("B, brown, green, red, 0.25\n")
    f.write("C, red, red, red, 0.25\n")
    f.write("D, yellow, violet, red, 0.25\n")
    f.write("E, brown, grey, red, 0.5\n")
    f.write("F, blue, gray, brown, 0.5\n")
    f.write("G, brown, red, red, 0.25\n")


# the function as it was given to you:
# a dict from each resistor's letter to a tuple: the colors of its three bands, and its P_max (W)
def read_kit(path):
    kit = {}
    with open(path, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            kit[parts[0]] = (parts[1], parts[2], parts[3], float(parts[4]))
    return kit
```

</div>

## שלב אחר שלב

הסעיפים כאן זהים לסעיפי העמוד.

**1. קבצים: קריאת הערכה.**

<div dir="ltr" style="text-align: left">

```python
kit = read_kit("kit.txt")
print(kit["A"])                         # (' brown', ' black', ' red', 0.5)
print(color_digit[kit["A"][0]])         # KeyError: ' brown'

with open("kit.txt", "r") as f:
    first = f.readline()
print(first.split(","))                 # ['A', ' brown', ' black', ' red', ' 0.5\n']
float(" 0.5")                           # 0.5
```

</div>

בקובץ יש רווח אחרי כל פסיק, ו-`split(",")` משאיר אותו בתחילת כל חלק. המפתח `" brown"` אינו המפתח `"brown"`, ולכן החיפוש במילון נכשל. `float` מתעלמת מרווחים ומירידת שורה, ולכן <span dir="ltr">&#8288;$P_{max}$</span> נקרא נכון. התיקון:

<div dir="ltr" style="text-align: left">

```python
def read_kit(path):
    kit = {}
    with open(path, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            kit[parts[0]] = (parts[1].strip(), parts[2].strip(), parts[3].strip(), float(parts[4]))
    return kit

kit = read_kit("kit.txt")
len(kit) == 7                                   # True
kit["A"] == ("brown", "black", "red", 0.5)      # True
```

</div>

פתרון שקול: <span dir="ltr">`line.strip().split(", ")`</span>, עם רווח אחרי הפסיק.

**2. מילונים: קוד הצבעים.**

<div dir="ltr" style="text-align: left">

```python
def resistance(resistor):
    d1 = color_digit[resistor[0]]
    d2 = color_digit[resistor[1]]
    d3 = color_digit[resistor[2]]
    return (10 * d1 + d2) * 10**d3

resistance(kit["A"]) == 1000            # True
resistance(kit["F"]) == 680             # True

for label, resistor in kit.items():
    print(label, resistance(resistor))  # A..D are printed, then KeyError: 'grey' at E

for label, resistor in kit.items():
    for color in resistor[:3]:
        if color not in color_digit:
            print(label, color)         # E grey

color_digit["grey"] = color_digit["gray"]
print(len(color_digit))                 # 11
resistance(kit["E"]) == 1800            # True

R_values = [resistance(resistor) for resistor in kit.values()]
print(R_values)                         # [1000, 1500, 2200, 4700, 1800, 680, 1200]
```

</div>

הנגדים הגיעו משני ספקים, ואחד מהם כותב `grey` במקום `gray`. מבחינת המילון אלה שני מפתחות שונים, אף שבשבילנו זה אותו צבע. כששני מפתחות מקבלים אותו ערך, לוקחים אותו מהמפתח הקיים, ולא מקלידים אותו שוב.

**3. tuples: מנוסחה לפונקציה.**

<div dir="ltr" style="text-align: left">

```python
def led_circuit(R, V=V, V_led=V_LED):
    I = (V - V_led) / R
    P = I**2 * R
    return I, P

result = led_circuit(2200)
print(result)                           # (0.01009..., 0.2240...)
print(type(result), len(result))        # <class 'tuple'> 2
result[0]                               # the current alone: 0.01009...

I, P = led_circuit(2200)
abs(V * I - (V_LED * I + P)) < 1e-12    # True
```

</div>

`return I, P` מחזיר tuple **אחד** עם שני איברים. אפשר לשמור אותו במשתנה אחד ולגשת לאיברים לפי אינדקס, או לפרק אותו ישר לשני משתנים.

**4. קריאת קוד ו-f-strings.** `is_safe` מחזירה ערך בוליאני. `resistor[3]` הוא <span dir="ltr">&#8288;$P_{max}$</span> של הנגד. `I <= I_max` שומר על הנורית, ו-`P <= resistor[3]` על הנגד. עם `or` מספיק היה שאחד מהם יתקיים, ונגדים A, B ו-G היו נחשבים בטוחים.

<div dir="ltr" style="text-align: left">

```python
for label, resistor in kit.items():
    R = resistance(resistor)
    I, P = led_circuit(R)
    print(f"{label}: I = {I:.2e} A = {I * 1000:.1f} mA, P = {P:.3f} W (max {resistor[3]:.3f} W), safe: {is_safe(resistor)}")
# A: I = 2.22e-02 A = 22.2 mA, P = 0.493 W (max 0.500 W), safe: False     the LED burns
# B: I = 1.48e-02 A = 14.8 mA, P = 0.329 W (max 0.250 W), safe: False     the resistor overheats
# C: I = 1.01e-02 A = 10.1 mA, P = 0.224 W (max 0.250 W), safe: True
# D: I = 4.72e-03 A = 4.7 mA, P = 0.105 W (max 0.250 W), safe: True
# E: I = 1.23e-02 A = 12.3 mA, P = 0.274 W (max 0.500 W), safe: True
# F: I = 3.26e-02 A = 32.6 mA, P = 0.725 W (max 0.500 W), safe: False     both
# G: I = 1.85e-02 A = 18.5 mA, P = 0.411 W (max 0.250 W), safe: False     the resistor overheats
```

</div>

**5. קבצים: כתיבה והוספה.**

<div dir="ltr" style="text-align: left">

```python
with open("safe.txt", "w") as f:
    f.write("label,R_ohm,I_mA\n")

with open("safe.txt", "a") as f:
    for label, resistor in kit.items():
        if is_safe(resistor):
            R = resistance(resistor)
            I, P = led_circuit(R)
            f.write(f"{label},{R},{I * 1000:.1f}\n")

with open("safe.txt", "r") as f:
    print(len(f.readlines()))           # 4: the header and C, D, E (7 after running (b) twice)

best_label = ""
best_I = 0
with open("safe.txt", "r") as f:
    lines = f.readlines()
for line in lines[1:]:
    label, R, I_mA = line.strip().split(",")
    if float(I_mA) > best_I:
        best_label = label
        best_I = float(I_mA)
print(best_label, best_I)               # E 12.3
current_mA = best_I                     # 12.3
```

</div>

מצב `"a"` לא מוחק את מה שכבר בקובץ, אלא כותב לסופו. לכן הרצה שנייה של (ב) מוסיפה שוב את שלושת הנגדים, ובקובץ יש 7 שורות. מצב `"w"` מתחיל קובץ ריק בכל פעם.

## מה עומד מאחורי זה

חיפוש במילון דורש מפתח זהה **תו אחרי תו**: רווח מיותר או כתיב אחר של אותה מילה נותנים `KeyError`. `float` ו-`int` סלחניות לרווחים, אבל מילון לא. לפני שמחפשים, אפשר לבדוק בעזרת `in` אילו מפתחות חסרים, ולהוסיף אותם.

פונקציה שמחזירה כמה ערכים מחזירה tuple. אפשר לפרק אותו, או לגשת לאיבר לפי אינדקס. בכתיבה לקובץ, `"w"` מתחיל מחדש ו-`"a"` מוסיף לסוף, וזה הבדל שקל לפספס כשמריצים תא פעמיים.

## תשובות שגויות נפוצות

- **18.5:** בלי התנאי של ההספק: נגד G נראה בטוח.
- **22.2:** בלי התנאי של הנורית: נגד A נראה בטוח.
- **10.1:** <span dir="ltr">&#8288;$P_{max}$</span> של 0.25 וואט לכל הנגדים, במקום הערך של כל נגד.
- **13.3:** הזרם בלי <span dir="ltr">&#8288;$V_{LED}$</span>, כלומר <span dir="ltr">&#8288;$I = V/R$</span>.

## למי שסיים

<div dir="ltr" style="text-align: left">

```python
digit_color = {}
for color, digit in color_digit.items():
    digit_color[digit] = color
print(digit_color[8])                   # grey

s = str(3300)
print(digit_color[int(s[0])], digit_color[int(s[1])], digit_color[len(s) - 2])   # orange orange red

r = ("brown", "black", "red", 0.25)
bigger = r[:3] + (0.5,)
print(bigger)       # ('brown', 'black', 'red', 0.5)
print(r)            # ('brown', 'black', 'red', 0.25)
r[3] = 0.5          # TypeError: 'tuple' object does not support item assignment
```

</div>

גם `"gray"` וגם `"grey"` מקבלים את הספרה 8. במילון ההפוך הספרה 8 היא מפתח אחד, ולכן הצבע שהוכנס אחרון, `"grey"`, דורס את הקודם. tuple אי אפשר לשנות: <span dir="ltr">`r[:3] + (0.5,)`</span> יוצר tuple **חדש**, ו-`r` נשאר כמו שהיה.

<p><a href="../board.html?round=resistors">→ חזרה ללוח התשובות</a></p>
