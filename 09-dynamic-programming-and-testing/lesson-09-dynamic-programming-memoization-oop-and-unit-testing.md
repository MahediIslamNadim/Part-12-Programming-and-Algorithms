# Lesson 09: Dynamic Programming, Memoization, OOP ও Automated Unit Testing

> **টার্গেট লেভেল:** Zero Level থেকে Production-Ready Software Engineer  
> **সময়:** ২৫–৩০ মিনিট  
> **পূর্ববর্তী লেসন:** [Lesson 08: Trees, Graphs, BFS/DFS এবং Google Maps-এর Dijkstra Shortest Path](../08-graphs-trees-and-shortest-paths/lesson-08-trees-graphs-bfs-dfs-and-dijkstras-shortest-path.md)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myth)

কখনো দেখেছো একটি সাধারণ `Python` প্রোগ্রাম ৫০তম Fibonacci সংখ্যা বের করতে গিয়ে কম্পিউটার হ্যাং করে ফেলছে, অথচ মাত্র ৩ লাইন বদলে দিলেই সে ০.০০০১ সেকেন্ডে উত্তর দিয়ে দিচ্ছে? এই জাদুটির নাম **Dynamic Programming (DP)**। আর সেই কোড যখন হাজার লাইনের বড় প্রজেক্টে রূপ নেয়, তখন তাকে গুছিয়ে রাখার জন্য লাগে **Object-Oriented Programming (OOP)** এবং ভুল আটকাতে লাগে **Automated Unit Testing**।

- **প্রচলিত ভুল ধারণা (Common Myth):** "Dynamic Programming মানেই ভয়ংকর কঠিন জাদু, আর Unit Testing লেখা মানে শুধু সময় নষ্ট করা।"
- **আসল সত্য:** Dynamic Programming মানেই হলো—"একই হিসেব দুবার না করে খাতায় লিখে রাখা!" আর Unit Testing সময় নষ্ট করে না; বরং মাঝরাতে প্রোডাকশন সার্ভার ক্র্যাশ হওয়া থেকে তোমাকে বাঁচায়।

---

## ২. ELI5 গল্প ও Read-Aloud অংশ (সহজ ভাষায় বোঝা)

### গল্প: খাতায় উত্তর টুকে রাখা, ইটের ছাঁচ আর কারখানার কোয়ালিটি চেকার
ধরো, কেউ তোমাকে জিজ্ঞেস করল: "১+১+১+১+১ কত?" তুমি গুনে বললে "৫"। এবার সে সাথে আরেকটা "+১" যোগ করে জিজ্ঞেস করল: "এখন কত?" তুমি কি আবার ১ থেকে গুনবে? না! তুমি আগের উত্তর ৫ মনে রেখে শুধু বলবে "৬"! কম্পিউটারকে ঠিক এই বুদ্ধিটা শিখিয়ে দেওয়াকেই বলে **Memoization** বা **Dynamic Programming**।

এবার ধরো তুমি ১,০০০টি ড্রোন বানাবে। প্রতিটির জন্য কি আলাদা করে ফর্মুলা লিখবে? না, তুমি একটি **Blueprint বা ছাঁচ** বানাবে—সেটাই **Class (OOP)**। আর সেই ছাঁচ থেকে তৈরি প্রতিটি আসল ড্রোন হলো একটি **Object**।

সবশেষে, কারখানা থেকে ড্রোন বের হওয়ার আগে একজন স্বয়ংক্রিয় কোয়ালিটি চেকার প্রতিটি বাটন টিপে দেখে সব ঠিক আছে কি না। সফটওয়্যারে এই স্বয়ংক্রিয় চেকারের নামই **Unit Testing** (`pytest` বা `unittest`)।

### Read-Aloud অংশ (জোরে পড়ার জন্য)
আজ আমরা প্রফেশনাল সফটওয়্যার ইঞ্জিনিয়ারিংয়ের তিনটি শক্তিশালী হাতিয়ার শিখছি: Dynamic Programming, Object Oriented Programming এবং Automated Unit Testing। সাধারণ Recursion-এ কম্পিউটার একই ছোট সমস্যার উত্তর বারবার নতুন করে হিসেব করে সময় নষ্ট করে। Dynamic Programming-এ আমরা প্রতিটি সমাধান একবার বের করে একটি ডিকশনারি বা টেবিলে জমা রাখি, যাকে Memoization বলে। এতে ঘণ্টার কাজ মিলিসেকেন্ডে হয়ে যায়। অন্যদিকে OOP আমাদের ডেটা আর ফাংশনকে একটি Class-এর ভেতরে সুন্দরভাবে গুছিয়ে রাখার শক্তি দেয়। আর Automated Unit Testing হলো এমন ছোট ছোট টেস্ট কোড, যা প্রতিবার কোড বদলানোর পর এক ক্লিকেই বলে দেয় কোনো পুরোনো ফিচার ভেঙে গেল কি না।

---

## ৩. First Principles Breakdown ও আর্কিটেকচার ডায়াগ্রাম

1. **Dynamic Programming-এর ২টি শর্ত:**
   - **Overlapping Subproblems:** একই ছোট সমস্যা বারবার ফিরে আসা।
   - **Optimal Substructure:** ছোট অংশের সেরা উত্তর মিলে বড় সমস্যার সেরা উত্তর তৈরি হওয়া।
   - দুটি পদ্ধতি: **Top-Down (Memoization)** এবং **Bottom-Up (Tabulation)**।
2. **OOP-এর ৩টি মূল স্তম্ভ:**
   - **Encapsulation:** ডেটা (`Attributes`) ও কাজ (`Methods`) এক বাক্সে (`Class`) রাখা।
   - **Inheritance:** সাধারণ `Robot` ক্লাস থেকে `Drone` বা `Rover` ক্লাস বানিয়ে কোড পুনর্ব্যবহার করা।
   - **Polymorphism:** একই `move()` কমান্ডে ড্রোন আকাশে উড়বে আর রোভার চাকায় চলবে।
3. **Automated Unit Testing (`Arrange -> Act -> Assert`):**
   - ইনপুট সাজাও (`Arrange`), ফাংশন চালাও (`Act`), এবং প্রত্যাশিত উত্তরের সাথে মেলাও (`Assert`)।

```mermaid
flowchart TD
    A["বড় সমস্যা (যেমন fib(50))"] --> B{"Cache-এ উত্তর আছে?"}
    B -->|"হ্যাঁ (O(1) Lookup)"| C["সরাসরি সংরক্ষিত উত্তর ফিরিয়ে দাও"]
    B -->|"না"| D["একবার হিসেব করো ও Cache-এ রাখো"]
    D --> C
    E["OOP Class Blueprint"] --> F["Object Instance (Data + Methods)"]
    F --> G["Automated Unit Tests (pytest)"]
    G -->|"সব Pass"| H["নিরাপদ Deploy / Git Push"]
```

---

## ৪. গভীর বিজ্ঞান, গণিত ও ইঞ্জিনিয়ারিং স্তর (Deep Code, Big-O & Edge Cases)

### ১. সাধারণ Recursion বনাম Dynamic Programming (Python)

```python
# ১. ধীর Recursion: Time O(2^n) — n=45 হলেই কয়েক সেকেন্ড থেকে মিনিট লাগবে!
def fib_slow(n):
    if n <= 1:
        return n
    return fib_slow(n - 1) + fib_slow(n - 2)

# ২. Top-Down Memoization: Time O(n), Space O(n)
def fib_memo(n, cache=None):
    if cache is None:
        cache = {}
    if n <= 1:
        return n
    if n not in cache:
        cache[n] = fib_memo(n - 1, cache) + fib_memo(n - 2, cache)
    return cache[n]

# ৩. Bottom-Up Tabulation (Space Optimized): Time O(n), Space O(1)
def fib_fast(n):
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        prev2, prev1 = prev1, prev1 + prev2
    return prev1
```

### ২. OOP + Automated Unit Test উদাহরণ (`Python`)

```python
class BatteryPack:
    def __init__(self, capacity_mah, voltage=11.1):
        if capacity_mah <= 0:
            raise ValueError("Capacity must be positive")
        self.capacity_mah = capacity_mah
        self.voltage = voltage

    def energy_wh(self):
        return round((self.capacity_mah / 1000) * self.voltage, 2)


# Automated Unit Test (pytest বা সরাসরি assert দিয়ে)
def test_battery_energy():
    # Arrange
    pack = BatteryPack(capacity_mah=2200, voltage=11.1)
    # Act
    wh = pack.energy_wh()
    # Assert
    assert wh == 24.42, f"Expected 24.42, got {wh}"

test_battery_energy()
```

### ৩. Time ও Space Complexity তুলনা

| পদ্ধতি | `fib(50)` ধাপ সংখ্যা | Time Complexity | Space Complexity |
| :--- | :--- | :--- | :--- |
| **Naive Recursion** | $\approx 2.5 \times 10^{10}$ (অসম্ভব ধীর) | $O(2^n)$ | $O(n)$ (Call Stack) |
| **DP Memoization** | $\approx 50$ | $O(n)$ | $O(n)$ |
| **DP Bottom-Up (Optimized)** | $50$ | $O(n)$ | $O(1)$ |

### ৪. বাস্তব Edge Cases
- **Mutable Default Argument Bug:** `Python`-এ কখনো `def fib(n, cache={}):` লিখবে না! কারণ ডিফল্ট ডিকশনারি সব কলের মধ্যে শেয়ার হয়ে যায়; সবসময় `cache=None` ব্যবহার করো।
- **Over-Engineering with OOP:** ছোট ২০ লাইনের স্ক্রিপ্টে জোর করে ৫টি ক্লাস বানালে কোড জটিল হয়—যেখানে ডেটা আর বিহেভিয়ার একসাথে রাখতে হয়, সেখানেই OOP ব্যবহার করো।
- **Testing Edge Inputs:** ইউনিট টেস্টে শুধু সাধারণ সংখ্যা নয়, `0`, ঋণাত্মক সংখ্যা (`-5`), খালি লিস্ট (`[]`) এবং `None` দিয়ে টেস্ট করতে হয়।

---

## ৫. Game Theory ও World Lens

| বিশ্লেষণের দিক | বাস্তব প্রয়োগ |
| :--- | :--- |
| **Time-Space Tradeoff** | `Memoization`-এ তুমি একটু বাড়তি মেমোরি (`RAM`) খরচ করে বিশাল পরিমাণ `CPU` সময় বাঁচাও—এটি রিসোর্স অপ্টিমাইজেশনের সেরা উদাহরণ। |
| **Technical Debt vs. Compounding Speed** | আজ Unit Test না লিখলে ১০ মিনিট বাঁচে, কিন্তু ৬ মাস পর ছোট্ট একটা চেঞ্জ করতে গিয়ে ৫টা পুরোনো ফিচার ভেঙে ২ দিন নষ্ট হয়। টেস্ট হলো ভবিষ্যতের গতির ওপর বিনিয়োগ। |
| **Reliability Moat** | যে সফটওয়্যার বা `ESP` ফার্মওয়্যার প্রতিটি আপডেটের আগে অটোমেটেড টেস্ট পাস করে, ব্যবহারকারীর আস্থা তার ওপরই সবচেয়ে বেশি থাকে। |

---

## ৬. নৈতিকতা ও ধার্মিকতার নোঙর (Ethical & Moral Anchor)

সফটওয়্যার আজ ব্যাংক, হাসপাতাল, ড্রোন এবং নিরাপত্তার প্রতিটি স্তরে কাজ করে। তাড়াহুড়ো করে পরীক্ষা ছাড়া ত্রুটিপূর্ণ কোড ডেলিভারি দেওয়া মানে ব্যবহারকারীর আমানতের সাথে অবহেলা করা। **Unit Testing** এবং পরিচ্ছন্ন কোড লেখা হলো ডিজিটাল যুগের **আমানতদারি ও ইতকান (Excellence)**—যাতে তোমার তৈরি কোড কারো ক্ষতি না করে, বরং নির্ভরযোগ্য সেবা দেয়।

---

## ৭. Ultra-Creativity ও Cross-Domain Synthesis

- **DP + Supply Chain / Shop Inventory:** একটি মোবাইল রিপেয়ার শপে সীমিত বাজেটের মধ্যে কোন কোন আইসি ও টুলস কিনলে সর্বোচ্চ লাভ হবে—এটি ক্লাসিক **0/1 Knapsack Dynamic Programming** সমস্যা!
- **OOP + Embedded (`ESP`):** একটি `Sensor` বেস ক্লাস বানিয়ে তা থেকে `TempSensor`, `SoilMoistureSensor` এবং `BatterySensor` তৈরি করলে এক কোডেই পুরো স্মার্ট ফার্ম বা রোভার নিয়ন্ত্রণ করা যায়।

---

## ৮. Build-from-Scratch Challenge (৳০ হোম এক্সপেরিমেন্টসহ)

### ৳০ হোম এক্সপেরিমেন্ট: কাগজে সিঁড়ি চড়ার DP (Climbing Stairs)
1. একটি কাগজে ৫ ধাপের একটি সিঁড়ি আঁকো। নিয়ম হলো: তুমি এক লাফে ১ ধাপ অথবা ২ ধাপ উঠতে পারবে।
2. ১ম ধাপে যাওয়ার উপায় ১টি, ২য় ধাপে যাওয়ার উপায় ২টি (`1+1` বা `2`)।
3. ৩য় ধাপে যাওয়ার উপায় = ১ম ধাপের উপায় + ২য় ধাপের উপায় (`1 + 2 = 3`)। এভাবে ৪র্থ ধাপ = `2 + 3 = 5`, ৫ম ধাপ = `3 + 5 = 8`!
4. **শিক্ষা:** আগের দুটো সংখ্যা কাগজে লিখে রাখায় তোমাকে আর সব পথ নতুন করে আঁকতে হলো না—তুমি মাত্র ১০ সেকেন্ডে হাতে-কলমে **Bottom-Up Dynamic Programming** করে ফেললে!

### কোডিং চ্যালেঞ্জ (`Python`)
1. `fib_slow(35)` এবং `fib_fast(35)` দুটোই চালিয়ে `time.time()` দিয়ে সময়ের পার্থক্য মাপো।
2. একটি `Drone` ক্লাস বানাও যার `battery_percent` এবং `fly(minutes)` মেথড থাকবে, আর ৩টি `assert` টেস্ট লেখো (স্বাভাবিক ফ্লাইট, ০% ব্যাটারি, ঋণাত্মক মিনিট)।

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. `Memoization` (Top-Down) আর `Tabulation` (Bottom-Up)-এর মূল পার্থক্য কী?
2. `OOP`-তে `Class` আর `Object`-এর সম্পর্ক একটি বাস্তব উদাহরণ দিয়ে বলো।
3. একটি ভালো Unit Test-এর তিনটি ধাপ (`Arrange, Act, Assert`) কী কী?

---

## ১০. Mastery Checklist

- [ ] আমি বুঝি কীভাবে `Dynamic Programming` $O(2^n)$ সমস্যাকে $O(n)$-এ নামিয়ে আনে।
- [ ] আমি `Python`-এ `Class`, `__init__`, `Attributes` ও `Methods` লিখতে পারি।
- [ ] আমি `Arrange-Act-Assert` প্যাটার্নে Automated Unit Test লিখে Edge Cases যাচাই করতে পারি।
- [ ] আমি কাগজে সিঁড়ি চড়ার ৳০ এক্সপেরিমেন্ট নিজে সমাধান করেছি।

---

## ১১. ন্যাভিগেশন (Navigation)

| পূর্ববর্তী লেসন | মাস্টার ইনডেক্স | অডিও স্ক্রিপ্ট |
| :--- | :--- | :--- |
| [Lesson 08: Trees, Graphs, BFS ও Dijkstra](../08-graphs-trees-and-shortest-paths/lesson-08-trees-graphs-bfs-dfs-and-dijkstras-shortest-path.md) | [Part 00: Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | [Lesson 09 অডিও স্ক্রিপ্ট](lesson-09-audio-script.txt) |
