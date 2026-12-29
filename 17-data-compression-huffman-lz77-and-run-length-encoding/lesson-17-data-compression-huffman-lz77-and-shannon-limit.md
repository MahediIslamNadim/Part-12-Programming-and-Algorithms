# Lesson 17: Data Compression (RLE, Huffman Coding ও LZ77/ZIP) — কীভাবে একটি ১০০ MB ফাইল ১টি বিটও না হারিয়ে মাত্র ১০ MB-তে সংকুচিত হয়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি Lossless বনাম Lossy কম্প্রেশনের মূল বিজ্ঞান, Run-Length Encoding (RLE), Prefix-Free Huffman Tree ও LZ77 (ZIP/gzip)-এর অ্যালগরিদম এবং Shannon Entropy-র অমোঘ সীমা (কেন কোনো ফাইলকে অসীম ছোট করা যায় না) শূন্য থেকে কোডে তৈরি করতে পারবেন।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-12-Programming-and-Algorithms` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: Big-O ও Sorting](../07-algorithms-big-o-and-sorting/lesson-07-big-o-notation-recursion-and-sorting-algorithms.md), [Lesson 08: Trees ও Graphs](../08-graphs-trees-and-shortest-paths/lesson-08-trees-graphs-bfs-dfs-and-dijkstras-shortest-path.md), [Part 02 Lesson 11: Shannon Entropy](https://github.com/MahediIslamNadim/Part-02-Thinking-Logic-Math/blob/main/11-information-theory-and-fourier-math/lesson-11-fourier-transform-shannon-entropy-and-signal-to-noise.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math` (Information Theory), `Part-13-Operating-Systems`, `Part-14-Networking-and-Security` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain Text)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** আপনি একটি ১০০ মেগাবাইটের বড় টেক্সট বা লগ ফাইলকে `.zip` বা `.gz` করলেন—আর মুহূর্তেই সেটি ছোট হয়ে মাত্র ১০ মেগাবাইট হয়ে গেল! আবার যখন ফাইলটি Unzip করলেন, তখন একটি অক্ষর বা একটি বিটও নষ্ট না হয়ে হুবহু আগের ১০০ মেগাবাইট ফিরে এল! কীভাবে জাদুর মতো ৯০ মেগাবাইট ডেটা হাওয়ায় মিলিয়ে গিয়ে আবার হুবহু ফিরে আসে? আর যদি তাই হয়, তবে সেই ১০ মেগাবাইট `.zip` ফাইলটিকে আবার বারবার `.zip` করলে সেটি কেন ১ বাইটে নেমে আসে না?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন ZIP ফাইল মানে ডেটাকে “চেপে ঘন করে” রাখা হয়, কিংবা যেকোনো ফাইলকেই ZIP করলে ছোট হয়ে যায়। বাস্তবে আপনি কোনো JPEG ছবি, MP4 ভিডিও বা আগে থেকেই এনক্রিপ্ট/জিপ করা ফাইলকে আবার ZIP করলে সেটি ছোট তো হয়ই না, উল্টো **হেডারের কারণে কয়েক বাইট বড় হয়ে যায়!** কম্প্রেশন আসলে কোনো যাদু নয়—এটি কেবল ডেটার ভেতরের **পুনরাবৃত্তি (Redundancy) ও প্যাটার্ন** সরিয়ে ফেলার গণিত।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তোমাকে তোমার বন্ধুকে ফোনে একটা বিশাল ছবির রঙের তালিকা বলতে হবে: “সাদা, সাদা, সাদা, সাদা, সাদা, সাদা, সাদা, সাদা, সাদা, সাদা, লাল, লাল, লাল”। তুমি কি এতবার বলবে? মোটেও না! তুমি স্মার্টলি বলবে: **“১০টা সাদা, ৩টা লাল”**। দেখো, একটি তথ্যও হারায়নি, অথচ কথা কমে অর্ধেকেরও কম হয়ে গেল! কম্পিউটারে এর নাম **Run-Length Encoding (RLE)**। আর যদি তুমি বাংলা বা ইংরেজি লেখো, দেখবে ‘e’ বা ‘া’-কার বারবার আসে, কিন্তু ‘z’ বা ‘ঞ’ কদাচিৎ আসে। তাই সবচেয়ে বেশি আসা অক্ষরের জন্য একদম ছোট্ট কোড (যেমন `0`) আর কম আসা অক্ষরের জন্য বড় কোড (যেমন `11101`) রাখলেই পুরো বই অর্ধেক জায়গায় এঁটে যাবে—এটাই **Huffman Coding**!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি খেয়াল করেছ, আমরা যখন মেসেজে লিখি 'হাহাহাহাহা' বা 'আআআআআ', তখন বারবার একই অক্ষর লিখতে অনেক জায়গা লাগে? যদি বলি '৫ বার হা', তবে কি বন্ধু ঠিক একই জিনিস বুঝবে? কম্পিউটারের জিপ ফাইল ঠিক এই বুদ্ধিটাই খাটায়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

আধুনিক সমস্ত Lossless কম্প্রেশন (ZIP, gzip, PNG, Zstandard) তিনটি মূল স্তম্ভের ওপর দাঁড়িয়ে আছে:

1. **Run-Length Encoding (RLE — পরপর পুনরাবৃত্তি সংক্ষেপণ):**
   `AAAAABBBCC` → `5A3B2C`। ফ্যাক্স মেশিন, সাধারণ কার্টুন ইমেজ বা সাদাকালো স্ক্যানে এটি দুর্দান্ত কাজ করে। কিন্তু যদি কোনো টেক্সটে পরপর একই অক্ষর না থাকে (`ABCDEF`), তবে `1A1B1C1D1E1F` হয়ে সাইজ উল্টো দ্বিগুণ হয়ে যাবে!
2. **Huffman Coding (ফ্রিকোয়েন্সি-ভিত্তিক Variable-Length কোড):**
   সাধারণ ASCII-তে প্রতিটি অক্ষর ৮ বিট জায়গা নেয়—তা সেটি `e` হোক বা `z`। ডেভিড হাফম্যান ১৯৫২ সালে দেখালেন: একটি **Binary Tree (Min-Heap ব্যবহার করে)** বানিয়ে সবচেয়ে বেশি ব্যবহৃত অক্ষরকে রুট-এর কাছে (২–৩ বিট) আর বিরল অক্ষরকে নিচে (১০–১২ বিট) বসালে গড় বিট সংখ্যা নাটকীয়ভাবে কমে যায়। এর সবচেয়ে সুন্দর বৈশিষ্ট্য হলো **Prefix-Free Property**—কোনো অক্ষরের কোড অন্য কোনো অক্ষরের কোডের শুরু (Prefix) হয় না, তাই কোনো কমা বা স্পেস ছাড়াই বিট-স্ট্রিম নিখুঁতভাবে ডিকোড করা যায়!
3. **LZ77 / Sliding Window (শব্দগুচ্ছের পুনরাবৃত্তি — ZIP/DEFLATE-এর মূল শক্তি):**
   যেকোনো বই বা কোডে শুধু অক্ষর নয়, পুরো শব্দ ও বাক্যাংশ বারবার আসে (যেমন `function`, `বাংলাদেশ`, `return`)। LZ77 আগের কয়েক কিলোবাইট ডেটাকে একটি “Dictionary Window” হিসেবে মনে রাখে। পরে একই শব্দগুচ্ছ এলে সেটি পুরোটা না লিখে শুধু একটি ছোট্ট পয়েন্টার `(distance, length)` লিখে দেয়—যার মানে “৫০ ঘর পেছনে যাও এবং সেখান থেকে ৯টি অক্ষর কপি করো!” আধুনিক **DEFLATE (ZIP / gzip / PNG)** আসলে **LZ77 + Huffman Coding**-এর যুগলবন্দি!

```mermaid
flowchart LR
    A["Raw Input Data (100 MB Text/Log)"] --> B["LZ77 Sliding Window (Replace Repeated Phrases with (dist, len))"]
    B --> C["Frequency Counter & Min-Heap"]
    C --> D["Huffman Binary Tree (Prefix-Free Variable-Length Codes)"]
    D --> E["Compressed Bitstream (.zip / .gz — ~10 MB)"]
    E --> F["Exact Lossless Decompression (100% Bit-Identical Output)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **১. Shannon's Source Coding Theorem (কম্প্রেশনের অমোঘ সীমা):**
  ক্লদ শ্যানন ১৯৪৮ সালে প্রমাণ করেন, কোনো ডেটা সোর্সে প্রতিটি প্রতীক $x_i$ আসার সম্ভাবনা $p(x_i)$ হলে, তার গড় সর্বনিম্ন বিট-প্রতি-প্রতীক (Entropy $H$) হবে:
  $$H(X) = -\sum_{i=1}^{n} p(x_i) \log_2 p(x_i) \text{ (bits/symbol)}$$
  কোনো Lossless অ্যালগরিদমই গড়ে $H(X)$ বিটের চেয়ে কম জায়গায় ডেটা সংকুচিত করতে পারবে না!

* **২. Pigeonhole Principle (কেন সব ফাইল ছোট করা সম্ভব নয়?):**
  ধরুন আপনি $N$-বিটের সমস্ত ফাইলকে কমপক্ষে ১ বিট ছোট ($N-1$ বিট বা তার কমে) করতে চান। কিন্তু $N$-বিটের মোট সম্ভাব্য ফাইল আছে $2^N$ টি, আর $N-1$ বা তার কম বিটের মোট সম্ভাব্য ফাইল আছে মাত্র $2^N - 1$ টি! কবুতরের খোপের নীতি অনুযায়ী, অন্তত দুটি ভিন্ন ফাইল একই ছোট ফাইলে মিলে যাবে—অর্থাৎ Unzip করলে কোনটা আসল ফাইল তা আর বোঝা যাবে না! তাই এলোমেলো (High-Entropy) বা আগে থেকেই জিপ/এনক্রিপ্ট করা ফাইল কখনোই আরও ছোট হয় না।

* **৩. কম্প্রেশন অ্যালগরিদমের তুলনামূলক টেবিল:**

| অ্যালগরিদম / ফরম্যাট | ধরন | মূল কৌশল | কোথায় সেরা? | সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- | :--- |
| **RLE** | Lossless | পরপর এক অক্ষর গোনা | সাদাকালো ছবি, স্পার্স ডেটা | সাধারণ টেক্সটে সাইজ বাড়িয়ে দেয় |
| **Huffman Coding** | Lossless | ফ্রিকোয়েন্সি-ভিত্তিক Prefix-Free Tree | প্রতীকের অসম বণ্টনে (Text, JPEG-এর শেষ ধাপ) | পূর্ণসংখ্যার বিট লাগে (Fraction বিট পারে না) |
| **DEFLATE (ZIP / gzip)** | Lossless | LZ77 + Huffman Coding | ওয়েব ট্রাফিক (HTTP), সোর্স কোড, PNG | আধুনিক Zstd-এর চেয়ে ধীর |
| **Zstandard (Zstd)** | Lossless | LZ77 + Finite State Entropy (ANS) | Linux কার্নেল, ডেটাবেস, আধুনিক ক্লাউড ব্যাকআপ | সামান্য বেশি RAM লাগে |
| **JPEG / MP3 / H.265** | **Lossy** | মানুষের চোখ/কান যা বোঝে না তা ফেলে দেওয়া (DCT) | ছবি, অডিও, ভিডিও (১০–১০০ গুণ ছোট!) | ফেলে দেওয়া তথ্য আর কখনো ফেরত আসে না |

* **Python সিমুলেশন (শূন্য থেকে পূর্ণাঙ্গ Huffman Encoder, Decoder ও Shannon Entropy যাচাই):**

```python
import heapq
import math
from collections import Counter

def build_huffman_codes(text):
    freq = Counter(text)
    # Min-Heap: প্রতিটি উপাদান [ওজন, [অক্ষর, কোড]]
    heap = [[weight, [char, ""]] for char, weight in freq.items()]
    heapq.heapify(heap)
    while len(heap) > 1:
        lo = heapq.heappop(heap)
        hi = heapq.heappop(heap)
        for pair in lo[1:]:
            pair[1] = "0" + pair[1]
        for pair in hi[1:]:
            pair[1] = "1" + pair[1]
        heapq.heappush(heap, [lo[0] + hi[0]] + lo[1:] + hi[1:])
    return dict(heap[0][1:])

def shannon_entropy(text):
    n = len(text)
    freq = Counter(text)
    return -sum((c / n) * math.log2(c / n) for c in freq.values())

sample = "BANGLADESH POLYMATH CURRICULUM ENGINEERING AND ALGORITHMS"
codes = build_huffman_codes(sample)
encoded = "".join(codes[ch] for ch in sample)

# ডিকোডিং (Prefix-Free হওয়ায় কোনো সেপারেটর লাগে না!)
rev_codes = {v: k for k, v in codes.items()}
decoded, buf = [], ""
for bit in encoded:
    buf += bit
    if buf in rev_codes:
        decoded.append(rev_codes[buf])
        buf = ""
decoded_str = "".join(decoded)

assert decoded_str == sample
raw_bits = len(sample) * 8
comp_bits = len(encoded)
H = shannon_entropy(sample)

print(f"মূল সাইজ (8-bit ASCII)    : {raw_bits} bits")
print(f"Huffman কম্প্রেসড সাইজ   : {comp_bits} bits (সাশ্রয় {(1 - comp_bits/raw_bits)*100:.1f}%)")
print(f"গড় বিট/অক্ষর             : {comp_bits/len(sample):.2f} bits | Shannon তাত্ত্বিক সীমা: {H:.2f} bits")
print(f"১০০% হুবহু ডিকোড সফল?    : {decoded_str == sample}")
```

* **Edge Cases ও Failure Modes (বাস্তবে কোথায় বিপদ ঘটে?):**
  1. **Zip Bomb (`42.zip`):** মাত্র ৪২ কিলোবাইটের একটি বিশেষভাবে সাজানো `.zip` ফাইলের ভেতরে লক্ষ লক্ষ শূন্য (`0x00`) একাধিক স্তরে কম্প্রেস করা থাকে—যার আনজিপ সাইজ **৪.৫ পেটাবাইট**! কোনো অ্যান্টিভাইরাস বা সার্ভার অন্ধভাবে এটি আনজিপ করতে গেলেই RAM ও ডিস্ক ভরে ক্র্যাশ করে (Denial of Service)।
  2. **CRIME / BREACH Security Attack (HTTPS-এ কম্প্রেশন ফাঁদ):** যদি গোপন সেশন কুকি আর ইউজারের ইনপুট একসাথে gzip কম্প্রেস করে এনক্রিপ্ট করা হয়, তবে হ্যাকার ইনপুটে অনুমান করা অক্ষর পাঠিয়ে কম্প্রেসড সাইজ কমেছে কি না দেখে গোপন কুকি চুরি করতে পারে! এজন্য আধুনিক TLS-এ কম্প্রেশন বন্ধ রাখা হয়।
  3. **ছোট ফাইলে Overhead:** মাত্র ২০ বাইটের ফাইল জিপ করলে Huffman Tree বা হেডার সংরক্ষণ করতেই ৫০ বাইট লেগে যায়—তাই `ESP` বা মাইক্রোকন্ট্রোলারে ছোট IoT প্যাকেটে কম্প্রেশন উল্টো ক্ষতিকর হতে পারে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ভিডিও প্ল্যাটফর্ম ও ক্লাউড কোম্পানি (ব্যান্ডউইথ ও স্টোরেজ বিল কমাতে চায়), ইউজার (কম ডেটায় দ্রুত HD ভিডিও ও ডাউনলোড চায়) এবং হার্ডওয়্যার নির্মাতা (ডেডিকেটেড কোডেক চিপ বানায়)। |
| **Dominant Strategy** | **Zstd / Brotli + Open Royalties-Free Codecs (যেমন AV1 / Opus)** ব্যবহার করা—যাতে একদিকে পেটেন্ট লাইসেন্স ফি না লাগে, অন্যদিকে সর্বোচ্চ গতি ও কম্প্রেশন পাওয়া যায়। |
| **Red-Ocean / Exploitation Trap** | ইন্টারনেটে মাঝে মাঝেই ভুয়া “ম্যাজিকাল অ্যালগরিদম — যেকোনো ১ GB ফাইলকে ১ KB বানাই!” বলে স্ক্যাম বা ভুয়া স্টার্টআপ আসে। Pigeonhole Principle ও Shannon Entropy জানলে ১ সেকেন্ডেই বুঝতে পারবেন এটি গাণিতিকভাবে অসম্ভব! |
| **Second-Order Effects** | ভালো কম্প্রেশন শুধু স্টোরেজই বাঁচায় না—পুরো পৃথিবীর ডেটা সেন্টারের বিদ্যুৎ খরচ ও ইন্টারনেটের কার্বন নিঃসরণ লক্ষ লক্ষ টন কমিয়ে দেয়। এমনকি আধুনিক **LLM (Large Language Model)**-এর প্রি-ট্রেইনিংও গাণিতিকভাবে টেক্সটের সর্বোচ্চ কম্প্রেশন (Cross-Entropy Minimization)! |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** আমাদের মানবদেহের মাত্র ১ গ্রাম **DNA**-তে প্রায় ২১৫ পেটাবাইট (২১ কোটি ৫০ লক্ষ গিগাবাইট!) তথ্য সংরক্ষিত থাকতে পারে—মানুষের তৈরি যেকোনো ZIP বা SSD-র চেয়ে কোটি গুণ ঘন। আর কথায় অপ্রয়োজনীয় পুনরাবৃত্তি কমিয়ে অল্প শব্দে গভীর অর্থ প্রকাশ করা (জাওয়ামিউল কালিম) নবীজীর (সা.) অন্যতম সুন্দর গুণ।
* **নৈতিক সীমারেখা (Red Lines):** Zip Bomb তৈরি করে কারও সার্ভার ক্র্যাশ করানো বা Lossy কম্প্রেশন ব্যবহার করে আইনি/সাংবাদিকতা প্রমাণের ছবি-ভিডিও ইচ্ছাকৃতভাবে বিকৃত করা সম্পূর্ণ অনৈতিক।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কারও সাথে কথা বলি বা রিপোর্ট লিখি, তখন কি আমি অপ্রয়োজনীয় কথা বাড়িয়ে সময় নষ্ট করি, নাকি তথ্যকে পরিষ্কার, সংক্ষিপ্ত ও নির্ভুলভাবে (High Signal-to-Noise) উপস্থাপন করি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **Huffman Coding ↔ Morse Code (ইতিহাস):** কম্পিউটার আবিষ্কারের ১০০ বছর আগেই স্যামুয়েল মোর্স ইংরেজি ছাপাখানার অক্ষরের সংখ্যা গুনে সবচেয়ে বেশি ব্যবহৃত `E`-এর জন্য মাত্র ১টি ডট (`.`) আর বিরল `Q`-এর জন্য ৪টি সংকেত (`--.-`) দিয়েছিলেন!
  - **Data Compression ↔ AI / LLM (Part 15):** বিখ্যাত “Hutter Prize” অনুযায়ী, যে অ্যালগরিদম উইকিপিডিয়াকে সবচেয়ে ছোট করে কম্প্রেস করতে পারে, সেটিই সবচেয়ে ভালো ভবিষ্যদ্বাণী (Next-Token Prediction) করতে পারে—অর্থাৎ **Compression is Intelligence!**
* **"What If?" চ্যালেঞ্জ:** ধরুন বাংলাদেশের প্রত্যন্ত হাওর বা পাহাড়ি অঞ্চলে একটি `ESP` আবহাওয়া স্টেশন প্রতি মিনিটে তাপমাত্রা ও আর্দ্রতা LoRa দিয়ে পাঠাচ্ছে। যেহেতু পরপর দুই মিনিটের তাপমাত্রা খুব কম বদলায় (যেমন `28.1, 28.2, 28.2, 28.1`), আপনি যদি পুরো সংখ্যা না পাঠিয়ে শুধু আগের মানের সাথে পার্থক্য (**Delta Encoding**: `+0.1, 0, -0.1`) পাঠান, তবে ব্যাটারি ও ব্যান্ডউইথ কত শতাংশ সাশ্রয় হবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   - **কাগজ-কলমে RLE ও Huffman গেম (৳০):** কাগজে লিখুন `WWWWWWWWWWBBWWWWWWWWWWWWBBBB`। প্রথমে গুনুন এতে কতটি অক্ষর আছে (২৮টি)। এবার RLE করে লিখুন `10W2B12W4B` (মাত্র ১০টি অক্ষর—৬৪% সাশ্রয়!)। এরপর যেকোনো একটি ২-লাইনের বাংলা কবিতার সবচেয়ে বেশি আসা ৫টি অক্ষর গুনে তাদের জন্য ছোট বাইনারি কোড বানান এবং বন্ধুকে ব্যাখ্যা করুন কেন একটি আগে থেকে জিপ করা ফাইলকে আবার জিপ করলে ছোট হয় না (`Feynman Test`)।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python Huffman কোডের সাথে একটি **LZ77 Encoder/Decoder** (মাত্র ২৫ লাইন Python) যুক্ত করুন এবং দেখুন একটি বড় রিপিটেটিভ লগ ফাইলে (যেমন ১,০০০ লাইন `ESP` সেন্সর লগ) শুধু Huffman বনাম `LZ77 + Huffman`-এ কম্প্রেশন রেশিও কতটা বাড়ে।
3. **PhD+ (Research & Invention):**
   - কেন Huffman Coding প্রতিটি প্রতীকের জন্য পূর্ণসংখ্যার বিট ($\ge 1\text{ bit}$) দিতে বাধ্য হয় (ফলে $p=0.99$ হলেও ১ বিট লাগে, অথচ আদর্শ $-\log_2(0.99) \approx 0.014\text{ bit}$), এবং কীভাবে **Arithmetic Coding** ও **Asymmetric Numeral Systems (ANS — যা Zstandard ব্যবহার করে)** এই সীমা ভেঙে শ্যানন এনট্রপির ০.১%-এর মধ্যে পৌঁছে যায়, তা একটি ছোট্ট Python প্রোটোটাইপে প্রমাণ করুন।

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

1. **প্রশ্ন ১:** কোনো ফাইল একবার `.zip` করার পর আবার `.zip` করলে সেটি আরও ছোট হয় না কেন?
   <details><summary>উত্তর দেখুন</summary>প্রথমবার জিপ করার সময়ই ফাইলের প্রায় সমস্ত পুনরাবৃত্তি (Redundancy) সরিয়ে ফেলা হয়, ফলে আউটপুট ডেটার Entropy সর্বোচ্চ (প্রায় এলোমেলো বিটের মতো) হয়ে যায়। Pigeonhole Principle ও Shannon Limit অনুযায়ী হাই-এনট্রপি ডেটাকে Lossless উপায়ে আরও ছোট করা অসম্ভব।</details>
2. **প্রশ্ন ২:** Huffman Coding-এ “Prefix-Free” হওয়ার সুবিধা কী?
   <details><summary>উত্তর দেখুন</summary>কোনো অক্ষরের কোড অন্য কোনো অক্ষরের কোডের শুরু না হওয়ায় বিটগুলোর মাঝখানে কোনো কমা বা স্পেস না দিয়েই একটানা বিট-স্ট্রিম থেকে বাম থেকে ডানে পড়ে নিখুঁতভাবে প্রতিটি অক্ষর আলাদা করা যায়।</details>
3. **প্রশ্ন ৩:** একটি মেডিকেল এক্স-রে বা ব্যাংক ডেটাবেসের ব্যাকআপে Lossy নাকি Lossless কম্প্রেশন ব্যবহার করা উচিত?
   <details><summary>উত্তর দেখুন</summary>অবশ্যই Lossless কম্প্রেশন। কারণ Lossy কম্প্রেশনে সূক্ষ্ম ডেটা স্থায়ীভাবে হারিয়ে যায়, যা এক্স-রে ডায়াগনসিস বা ব্যাংকের টাকার হিসাবে মারাত্মক ভুল ঘটাতে পারে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (RLE, Huffman এবং কেন জিপ-এর ওপর জিপ কাজ করে না তা বোঝাতে পারি)।
- [ ] Shannon Entropy, Pigeonhole Principle এবং LZ77 + Huffman (DEFLATE)-এর মূল কাঠামো বুঝেছি।
- [ ] Python-এ Huffman Encoder/Decoder কোড চালিয়ে ১০০% নিখুঁত ডিকোডিং যাচাই করেছি।
- [ ] **৳০ কাগজ-কলমে কম্প্রেশন এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Regex, Finite Automata, Parsers ও AST](../16-regex-automata-parsers-and-domain-specific-languages/lesson-16-regex-finite-automata-parsers-and-ast.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18 (আসছে...)` |
