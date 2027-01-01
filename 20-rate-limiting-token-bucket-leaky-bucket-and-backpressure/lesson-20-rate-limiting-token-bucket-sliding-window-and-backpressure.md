# Lesson 20: Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window) ও Backpressure — হঠাৎ ১ লক্ষ রিকোয়েস্ট এলে সার্ভার ক্র্যাশ না করে কীভাবে ট্রাফিক সামলায়?

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কীভাবে `Fixed Window`, `Sliding Window`, `Token Bucket`, `Leaky Bucket` এবং `Backpressure` অ্যালগরিদম ব্যবহার করে কোনো `API` বা সার্ভারকে হঠাৎ ট্রাফিক স্পাইক (`Traffic Spike`) ও `DDoS` থেকে বাঁচিয়ে স্থির ও ন্যায্য গতিতে চালানো হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-12-Programming-and-Algorithms` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৯০ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 10: Async, Caching ও System Design](../10-concurrency-async-and-system-design/lesson-10-async-concurrency-caching-and-scalable-system-design.md), [Lesson 13: Event-Driven ও Message Queues](../13-event-driven-architecture-message-queues-and-stream-processing/lesson-13-event-driven-architecture-kafka-queues-and-stream-processing.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-13-Operating-Systems`, `Part-14-Networking-and-Security`, `Part-05-Game-Theory-and-World` |
| **Audio / Visual লিংক** | [Lesson 20 Audio Script](./lesson-20-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ঈদের আগের রাতে রেলের টিকিট ছাড়া হলো, অথবা কোনো ই-কমার্স সাইটে ১ টাকার ফ্ল্যাশ সেল শুরু হলো। মাত্র ১ সেকেন্ডে ১ লক্ষ মানুষ "Buy Now" বাটনে ক্লিক করল! তোমার সার্ভার প্রতি সেকেন্ডে সর্বোচ্চ ২,০০০ রিকোয়েস্ট প্রসেস করতে পারে। এখন সার্ভার যদি সবার রিকোয়েস্ট একসাথে ভেতরে ঢুকতে দেয়, তবে `RAM` ও ডাটাবেস জ্যাম হয়ে পুরো ওয়েবসাইটই ডাউন হয়ে যাবে—কেউই টিকিট কাটতে পারবে না! কিন্তু বড় কোম্পানিগুলো কীভাবে ঠিক ২,০০০ জনকে ভেতরে ঢুকিয়ে বাকিদের ভদ্রভাবে "একটু পরে চেষ্টা করুন (`HTTP 429 Too Many Requests`)" বলে সিস্টেমকে বাঁচিয়ে রাখে?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন প্রোগ্রামাররা ভাবেন, *"প্রতি মিনিটে ১০টা রিকোয়েস্ট লিমিট বসালেই তো হয়ে গেল—মিনিট বদলালেই কাউন্টার ০ করে দেব!"* কিন্তু এখানে একটি ভয়ংকর ফাঁদ আছে (`Boundary Burst Bug`): কোনো হ্যাকার বা বট যদি `১২:০০:৫৯` সেকেন্ডে ১০টা রিকোয়েস্ট পাঠায় এবং ঠিক পরের সেকেন্ডে `১২:০১:০০`-তে আরও ১০টা রিকোয়েস্ট পাঠায়, তবে ২ সেকেন্ডের মধ্যেই তোমার লিমিটের **দ্বিগুণ (২০টা)** রিকোয়েস্ট সার্ভারে ঢুকে পড়ে সার্ভারকে ধ্বংস করে দেবে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো একটি মেলায় নাগরদোলায় চড়ার জন্য বিশাল লাইন পড়েছে। মেলার গেটে দুজন ভিন্ন দারোয়ান রাখা যেতে পারে। প্রথম দারোয়ানের হাতে আছে একটা **টোকেনের বালতি (`Token Bucket`)**: প্রতি সেকেন্ডে বালতিতে ১টা করে নতুন টোকেন জমা হয়, আর বালতিতে সর্বোচ্চ ১০টা টোকেন ধরে। ১০ জন বন্ধু একসাথে এলে তারা বালতির ১০টা টোকেন নিয়ে সাথে সাথে ঢুকে যেতে পারে, কিন্তু বালতি খালি হয়ে গেলে পরের জনকে নতুন টোকেন আসা পর্যন্ত অপেক্ষা করতে হবে। আর দ্বিতীয় দারোয়ানের হাতে আছে একটা **ফুটো বালতি বা ফানেল (`Leaky Bucket`)**: ওপরে যত দ্রুতই পানি ঢালা হোক না কেন, ফানেলের সরু নল দিয়ে নিচে পানি পড়বে একদম নির্দিষ্ট, স্থির গতিতে; আর ফানেল ভরে উপচে পড়লে বাড়তি পানি ফেলে দেওয়া হবে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, একটা সরু মুখের বোতলে কল ছেড়ে একসাথে অনেক পানি ঢালতে গেলে পানি উপচে পড়ে যায়, কিন্তু ফানেল দিয়ে আস্তে আস্তে ঢাললে পুরো বোতল সুন্দরভাবে ভরে? তোমার কী মনে হয়, ইন্টারনেটের সার্ভারও যদি একসাথে লাখো মানুষের ক্লিক সামলাতে না পারে, তবে তার মুখে কেমন ফানেল বসানো উচিত?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Capacity vs Arrival Rate — Little's Law ও Queue Collapse):** কোনো সিস্টেমের প্রসেসিং ক্ষমতা $\mu$ (Service Rate)-এর চেয়ে যদি ইনকামিং রিকোয়েস্টের হার $\lambda$ (Arrival Rate) বেশি হয় ($\lambda > \mu$), তবে অপেক্ষার লাইন (`Queue`) অসীমের দিকে বাড়তে থাকে, ল্যাটেন্সি আকাশচুম্বী হয় এবং শেষে মেমরি শেষ হয়ে `Cascading Failure` ঘটে। তাই প্রবেশদ্বারেই অতিরিক্ত ট্রাফিক ছাঁটা (`Load Shedding`) বা ধীর করা অপরিহার্য।
2. **মৌলিক নিয়ম ২ (Burst Tolerance বনাম Smooth Outflow):**
   * **Token Bucket:** বালতির সাইজ $B$ (Burst Capacity) এবং রিফিল রেট $r$। এটি ছোট আকস্মিক ঢেউ (`Burst`) অনুমোদন করে, কিন্তু দীর্ঘমেয়াদে গড় গতি $r$-এর নিচে রাখে। (AWS, Stripe, Cloudflare-এ ব্যাপক ব্যবহৃত)।
   * **Leaky Bucket:** একটি ফিক্সড-সাইজ কিউ (`Queue`) যা সবসময় স্থির গতিতে আউটপুট দেয়—ডাউনস্ট্রিম ডাটাবেসকে যেকোনো স্পাইক থেকে বাঁচায়।
   * **Sliding Window Log / Counter:** চলমান সময়-জানালার হিসাব রাখে, ফলে `Fixed Window`-এর সীমান্ত-স্পাইক (`Boundary Burst`) পুরোপুরি বন্ধ হয়।
3. **কারণ ও ফলাফল (Backpressure):** শুধু ক্লায়েন্টকে রিজেক্ট করাই যথেষ্ট নয়। যখন ডাটাবেস ধীর হয়ে যায়, তখন সে ওপরের সার্ভিসকে সিগন্যাল পাঠায়—"আমি ব্যস্ত, পাঠানোর গতি কমাও!" এই উল্টোমুখী চাপ বা ফিডব্যাককেই বলে **Backpressure** (যেমন `TCP Flow Control` বা `Reactive Streams`)।

```mermaid
flowchart LR
    A["হঠাৎ ট্রাফিক স্পাইক (20 req / 2s)"] --> B["API Gateway / Rate Limiter"]
    B -->|"টোকেন আছে / জায়গা আছে"| C["Backend Server (স্থির প্রসেসিং রেট)"]
    B -->|"লিমিট অতিক্রম করেছে"| D["HTTP 429 Too Many Requests + Retry-After"]
    C -->|"লোড বেশি (Backpressure Signal)"| B
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Token Bucket আপডেট সূত্র:** সময় $t_{\text{prev}}$ থেকে $t_{\text{now}}$-এ এলে বালতির বর্তমান টোকেন সংখ্যা:
  $$\text{tokens}(t_{\text{now}}) = \min\Big(B,\; \text{tokens}(t_{\text{prev}}) + r \cdot (t_{\text{now}} - t_{\text{prev}})\Big)$$
  ২. **Sliding Window Counter অনুমান সূত্র:** বর্তমান উইন্ডোর elapsed অনুপাত $w \in [0, 1]$ হলে আনুমানিক রিকোয়েস্ট সংখ্যা:
  $$\text{EstCount} = C_{\text{prev}} \cdot (1 - w) + C_{\text{curr}}$$
  ৩. **Queue Stability শর্ত (Queueing Theory):** সিস্টেম স্থিতিশীল থাকতে হলে ইউটিলাইজেশন $\rho < 1$ হতে হবে:
  $$\rho = \frac{\lambda}{\mu} < 1$$

* **কোড / সিমুলেশন (Python — ৪টি Rate Limiter-এর লাইভ যুদ্ধ):**
  নিচের Python কোডটি `t = 9.0s` থেকে `10.9s` মাত্র ২ সেকেন্ডের মধ্যে ২০টি রিকোয়েস্টের একটি **Boundary Burst** আক্রমণ চালায় (নীতি: প্রতি ১০ সেকেন্ডে সর্বোচ্চ ১০ রিকোয়েস্ট) এবং প্রমাণ করে কেন `Fixed Window` ব্যর্থ হয় আর বাকি ৩টি কীভাবে কাজ করে!

```python
# Policy: 10 requests per 10 seconds (average 1 req/sec)
# Boundary Burst: 10 reqs at 9.0..9.9s + 10 reqs at 10.0..10.9s = 20 reqs in 2s!
timestamps = [round(9.0 + i * 0.1, 1) for i in range(10)] + [round(10.0 + i * 0.1, 1) for i in range(10)]

# 1. Fixed Window Counter (10s window, limit 10)
fw_counts, fw_allowed = {}, 0
for t in timestamps:
    win = int(t // 10)
    fw_counts[win] = fw_counts.get(win, 0) + 1
    if fw_counts[win] <= 10:
        fw_allowed += 1

# 2. Token Bucket (capacity=10, refill=1 token/sec)
tb_tokens, tb_last, tb_allowed = 10.0, 9.0, 0
for t in timestamps:
    tb_tokens = min(10.0, tb_tokens + (t - tb_last) * 1.0)
    tb_last = t
    if tb_tokens >= 1.0:
        tb_tokens -= 1.0
        tb_allowed += 1

# 3. Sliding Window Log (10s rolling window, limit 10)
sw_log, sw_allowed = [], 0
for t in timestamps:
    sw_log = [x for x in sw_log if t - x < 10.0]
    if len(sw_log) < 10:
        sw_log.append(t)
        sw_allowed += 1

# 4. Leaky Bucket (queue capacity=5, drain=1 req/sec)
lb_level, lb_last, lb_allowed = 0.0, 9.0, 0
for t in timestamps:
    lb_level = max(0.0, lb_level - (t - lb_last) * 1.0)
    lb_last = t
    if lb_level + 1.0 <= 5.0:
        lb_level += 1.0
        lb_allowed += 1

print("Burst Scenario: 20 requests in 2.0 seconds (t = 9.0s to 10.9s), Policy = 10 req / 10s")
print("Algorithm          | Allowed | Rejected | Boundary Burst Safe?")
print("-------------------+---------+----------+---------------------")
print(f"Fixed Window       | {fw_allowed:7d} | {20 - fw_allowed:8d} | NO (2x Spike Leak!)")
print(f"Token Bucket       | {tb_allowed:7d} | {20 - tb_allowed:8d} | Controlled Burst")
print(f"Sliding Window Log | {sw_allowed:7d} | {20 - sw_allowed:8d} | YES (Strict Limit)")
print(f"Leaky Bucket (Q=5) | {lb_allowed:7d} | {20 - lb_allowed:8d} | YES (Smooth Outflow)")
```

**যাচাইকৃত আউটপুট (Verified Output):**
```text
Burst Scenario: 20 requests in 2.0 seconds (t = 9.0s to 10.9s), Policy = 10 req / 10s
Algorithm          | Allowed | Rejected | Boundary Burst Safe?
-------------------+---------+----------+---------------------
Fixed Window       |      20 |        0 | NO (2x Spike Leak!)
Token Bucket       |      11 |        9 | Controlled Burst
Sliding Window Log |      10 |       10 | YES (Strict Limit)
Leaky Bucket (Q=5) |       6 |       14 | YES (Smooth Outflow)
```

* **তুলনামূলক টেবিল (Rate Limiting Algorithms Comparison):**

| অ্যালগরিদম | মেমরি খরচ | Burst অনুমোদন | Boundary Spike ঝুঁকি | সেরা ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **Fixed Window Counter** | সর্বনিম্ন ($O(1)$) | হ্যাঁ | বেশি (২× স্পাইক) | সাধারণ লগিং বা নন-ক্রিটিক্যাল কোটা |
| **Sliding Window Log** | বেশি ($O(N)$) | না | নেই (০%) | পেমেন্ট, ওটিপি বা হাই-সিকিউরিটি API |
| **Token Bucket** | খুব কম ($O(1)$) | নিয়ন্ত্রিত ($B$ পর্যন্ত) | কম | পাবলিক REST API, Cloud Gateway |
| **Leaky Bucket** | কম ($O(Q)$) | না (স্থির আউটফ্লো) | নেই | ডাটাবেস রাইট, পেমেন্ট গেটওয়ে ও IoT ইনজেশন |

* **Edge Cases ও Failure Modes:**
  1. **Distributed Race Condition:** একাধিক সার্ভার থাকলে লোকাল মেমরিতে কাউন্টার রাখলে কাজ করে না; আবার `Redis`-এ `GET` আর `SET` আলাদাভাবে চালালে দুটি সার্ভার একই টোকেন দুবার খরচ করে ফেলতে পারে। সমাধান: `Redis Lua Script` দিয়ে পুরো চেক-অ্যান্ড-আপডেটকে **Atomic** করা।
  2. **Retry Storm (Thundering Herd):** সার্ভার `429` পাঠালে লাখো ক্লায়েন্ট যদি ঠিক ১ সেকেন্ড পর আবার একসাথে রিট্রাই করে, তবে সার্ভার আর কখনোই উঠতে পারে না! সমাধান: ক্লায়েন্টে **Exponential Backoff with Jitter** (এলোমেলো বিরতি) ব্যবহার করা।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | স্বার্থপর ক্লায়েন্ট বা স্ক্র্যাপার বট চায় একাই সার্ভারের সব ব্যান্ডউইথ দখল করতে; প্ল্যাটফর্ম চায় সব বৈধ ইউজারের জন্য ন্যায্য সেবা নিশ্চিত করতে। |
| **Dominant Strategy** | **Fair-Share Isolation + Exponential Backoff:** প্রতিটি ইউজার বা `API Key`-এর জন্য আলাদা Token Bucket রাখা, যাতে একজনের স্প্যাম অন্যের সেবায় ব্যাঘাত না ঘটায়। |
| **Red-Ocean / Exploitation Trap** | রেট লিমিট না থাকলে বট-চালিত স্ক্যাল্পাররা ১ সেকেন্ডে সব টিকিট বা ডিসকাউন্ট পণ্য কিনে নেয়, আর সাধারণ মানুষ স্লো সাইট দেখে ফিরে যায়। |
| **Second-Order Effects** | `Rate Limiting` শুধু ক্র্যাশ ঠেকায় না—এটি ক্লাউড বিল (যেমন `AI API` বা ডাটাবেস খরচ) হঠাৎ অসীম হয়ে যাওয়া থেকেও কোম্পানিকে দেউলিয়া হওয়া হাত থেকে বাঁচায়। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** আমাদের শরীরের রক্তনালী ও হৃদপিণ্ডেও প্রাকৃতিক `Rate Limiting` ও `Backpressure` আছে—হঠাৎ অতিরিক্ত চাপ পড়লে রক্তনালী প্রসারিত বা সংকুচিত হয়ে মস্তিষ্ককে স্ট্রোক থেকে বাঁচায়। সীমা ও ভারসাম্য ছাড়া কোনো সিস্টেমই টেকে না।
* **নৈতিক সীমারেখা (Red Lines):** কোনো ওয়েবসাইটের অনুমতি ছাড়া বট দিয়ে ইচ্ছাকৃতভাবে `Rate Limit` বাইপাস করা বা `DDoS` চালিয়ে অন্যের বৈধ ব্যবসা বন্ধ করে দেওয়া ডিজিটাল জুলুম ও আইনত অপরাধ।
* **আত্মমূল্যায়ন প্রশ্ন:** আমার ব্যক্তিগত জীবনেও কি আমি কাজের চাপের ওপর একটি সুস্থ `Rate Limit` ও `Backpressure` রাখি, নাকি সব কাজ একসাথে নিতে গিয়ে নিজের শরীর ও মনকে ক্র্যাশ করিয়ে ফেলি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ (`ESP` IoT + ট্রাফিক ইঞ্জিনিয়ারিং):**
  * **হাইওয়ে র‍্যাম্প মিটারিং:** বড় শহরের এক্সপ্রেসওয়েতে ঢোকার মুখে লাল-সবুজ সিগন্যাল দিয়ে প্রতি ৫ সেকেন্ডে ১টি করে গাড়ি ঢুকতে দেওয়া হয়—এটি রাস্তার ওপর তৈরি একটি বাস্তব `Leaky Bucket`!
  * **`ESP` ওয়েব সার্ভার ও `MQTT` সুরক্ষা:** একটি ছোট `ESP` মাইক্রোকন্ট্রোলারের `RAM` খুব কম। তুমি যদি তোমার `ESP` হোম-অটোমেশন সার্ভারে মাত্র ১০ লাইনের একটি `Token Bucket` বসিয়ে দাও, তবে কেউ বারবার রিলোড করলেও বা ভুল লুপে `MQTT` মেসেজ পাঠালেও তোমার `ESP` কখনোই রিবুট বা হ্যাং হবে না!
* **"What If?" চ্যালেঞ্জ:** ধরো কোনো হাসপাতালের ইমারজেন্সি অ্যালার্ট ও সাধারণ মার্কেটিং নোটিফিকেশন—দুটোই একই `API Gateway` দিয়ে যায়। ট্রাফিক স্পাইক এলে তুমি কীভাবে **Priority Token Bucket** ডিজাইন করবে যাতে মার্কেটিং মেসেজ ড্রপ হলেও ১টি ইমারজেন্সি অ্যালার্টও কখনো বাদ না পড়ে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   * **৳০ ফানেল ও গ্লাস পরীক্ষা:** একটি প্লাস্টিকের ফানেল (বা কাগজের কোণ) খালি বোতলের মুখে বসিয়ে দ্রুত মগ দিয়ে পানি ঢালো। দেখো ফানেলের নিচে পানি সবসময় একটাই নির্দিষ্ট গতিতে পড়ছে (`Leaky Bucket`), আর বেশি জোরে ঢাললে ওপর দিয়ে উপচে পড়ে যাচ্ছে (`HTTP 429 Drop`)।
   * **Feynman Test:** তোমার ছোট ভাই বা বন্ধুকে নাগরদোলার টোকেন বালতি আর ফানেলের গল্প দিয়ে `Token Bucket` বনাম `Leaky Bucket`-এর পার্থক্য ২ মিনিটে বোঝাও।
2. **Level 2–3 (Builder / Engineer):**
   * উপরের Python কোডে `Token Bucket`-এর `refill` রেট `2.0` এবং `capacity = 6` করে চালাও। এরপর একটি `Python Flask` বা `FastAPI` রুটে অথবা `ESP` ওয়েব হ্যান্ডলারে ইন-মেমরি `Token Bucket` মিডলওয়্যার যুক্ত করে `HTTP 429` ও `Retry-After` হেডার রিটার্ন করাও।
3. **PhD+ (Research & Invention):**
   * `Redis Lua Script` দিয়ে একটি ডিস্ট্রিবিউটেড `GCRA` (Generic Cell Rate Algorithm) ইমপ্লিমেন্ট করো এবং `Token Bucket`-এর সাথে তার মেমরি ও ল্যাটেন্সি বেঞ্চমার্ক তুলনা করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

**প্রশ্ন ১:** প্রতি ১০ সেকেন্ডে ১০ রিকোয়েস্ট লিমিট থাকা সত্ত্বেও আমাদের সিমুলেশনে `Fixed Window` কেন ২ সেকেন্ডে ২০টি রিকোয়েস্টই ঢুকতে দিল?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

কারণ প্রথম ১০টি রিকোয়েস্ট এসেছিল ১ম উইন্ডোর শেষ সেকেন্ডে (`9.0s–9.9s`) এবং পরের ১০টি এসেছিল ২য় উইন্ডোর প্রথম সেকেন্ডে (`10.0s–10.9s`)। উইন্ডো বদলে যাওয়ায় কাউন্টার ০ হয়ে গিয়েছিল—এটিই `Boundary Burst Bug`।
</details>

**প্রশ্ন ২:** `Token Bucket` আর `Leaky Bucket`-এর মধ্যে মূল পার্থক্য কী?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

`Token Bucket` বালতিতে জমানো টোকেন থাকলে হঠাৎ ছোট `Burst` অনুমোদন করে, কিন্তু `Leaky Bucket` সবসময় একদম স্থির ও সমান গতিতে (`Smooth Outflow`) রিকোয়েস্ট ছাড়ে।
</details>

**প্রশ্ন ৩:** সার্ভার `HTTP 429` পাঠানোর পর ক্লায়েন্টের জন্য কেন `Exponential Backoff with Jitter` জরুরি?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

সব ক্লায়েন্ট যদি একই সময়ে আবার রিট্রাই করে, তবে `Retry Storm` তৈরি হয়ে সার্ভারকে আবার ডাউন করে দেবে। `Jitter` (এলোমেলো সময়) রিট্রাইগুলোকে ছড়িয়ে দিয়ে সার্ভারকে সুস্থ হতে সময় দেয়।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (টোকেন বালতি ও ফানেলের উপমা দিয়ে বোঝাতে পারি)।
- [ ] `Fixed Window Boundary Burst`, `Token Bucket`, `Leaky Bucket` ও `Backpressure` বুঝেছি।
- [ ] Python সিমুলেশন চালিয়ে ৪টি অ্যালগরিদমের আউটপুট তুলনা করেছি।
- [ ] `Game Theory`, নৈতিক সীমারেখা এবং ৳০ ফানেল এক্সপেরিমেন্ট সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 19: Spatial Indexing (Quadtree, R-Tree ও Geohash)](../19-spatial-data-structures-quadtrees-rtrees-geohash-and-h3/lesson-19-spatial-indexing-quadtree-geohash-and-nearest-neighbor-search.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `আসছে (Lesson 21)` |
