# Lesson 13: Event-Driven Architecture, Message Queues (Kafka) ও Stream Processing — লাখো রিকোয়েস্ট না হারিয়ে প্রসেস হয় কীভাবে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে বিকাশ, উবার, বা বড় ই-কমার্স সাইটগুলো ঈদের ভিড়ের মধ্যে প্রতি সেকেন্ডে লাখো অর্ডার ও পেমেন্ট কোনো ডেটা না হারিয়ে এবং ডাবল-চার্জ না করে প্রসেস করে—Message Queue, Append-Only Event Log (Kafka), Backpressure ও Idempotency-র প্রথম নীতি ব্যবহার করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-12-Programming-and-Algorithms` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build & Coding Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 10: Async, Caching ও System Design](../10-concurrency-async-and-system-design/lesson-10-async-concurrency-caching-and-scalable-system-design.md), [Lesson 11: Distributed Systems](../11-compilers-memory-management-and-distributed-systems/lesson-11-compilers-interpreters-memory-management-and-distributed-consensus.md), [Lesson 12: Database Internals ও ACID](../12-database-internals-b-trees-and-acid-transactions/lesson-12-database-internals-btrees-indexing-and-acid-transactions.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-05-Game-Theory-and-World`, `Part-04-Faith-Ethics-Character`, `Part-13-Operating-Systems`, `Part-14-Networking-and-Security` |
| **Audio / Visual লিংক** | [Lesson 13 অডিও স্ক্রিপ্ট (Plain-Text বাংলা)](lesson-13-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো ঈদের আগের রাতে একটি অনলাইন শপে হঠাৎ এক মিনিটে ৫০,০০০ মানুষ "Order Now" বাটনে ক্লিক করল! প্রতিটা অর্ডারের পর সিস্টেমকে ৫টা কাজ করতে হয়: পেমেন্ট কাটা, স্টক কমানো, SMS পাঠানো, ইমেইল ইনভয়েস তৈরি করা, এবং ডেলিভারি কোম্পানিকে জানানো। যদি SMS সার্ভারটা ৫ সেকেন্ডের জন্য হ্যাং হয়ে যায়, তবে কি পুরো ৫০,০০০ মানুষের অর্ডারই ব্যর্থ হয়ে যাবে? আবার কেউ নেটওয়ার্ক ধীর দেখে দুবার "Pay" বাটনে চাপ দিলে তার অ্যাকাউন্ট থেকে দুবার টাকা কেটে নেওয়া ঠেকানো হয় কীভাবে?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন প্রোগ্রামাররা ভাবেন "সব কাজ একই API কলের ভেতর একটার পর একটা (Synchronously) চালিয়ে দিলেই তো হয়ে গেল, আর সার্ভার স্লো হলে শুধু বড় CPU কিনব!" কিন্তু Synchronous সিস্টেমে কোনো একটি ছোট সার্ভিস (যেমন ইমেইল বা SMS) ধীর হলেই পুরো চেইন জ্যাম হয়ে সব সার্ভার ক্র্যাশ করে (**Cascading Failure**)। আধুনিক সফটওয়্যার ইঞ্জিনিয়াররা এই সমস্যা সমাধান করেন **Event-Driven Architecture** ও **Message Queue** দিয়ে।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** একটি জনপ্রিয় বিরিয়ানির দোকানের কথা ভাবো! কাস্টমার টাকা দেওয়ার পর ক্যাশিয়ার যদি নিজে রান্নাঘরে গিয়ে বিরিয়ানি রান্না করে এনে তারপর পরের কাস্টমারের টাকা নিতেন, তবে দোকানের সামনে ২ কিলোমিটার লাইন পড়ে যেত! এর বদলে ক্যাশিয়ার কেবল অর্ডারটা একটা কাগজের স্লিপে লিখে রান্নাঘরের লোহার রেলিং-এ (Queue) ঝুলিয়ে দেন আর কাস্টমারকে বলেন "আপনার টোকেন নম্বর ৪৫, ২ মিনিট বসুন!" রান্নাঘরের বাবুর্চিরা (Consumers) রেলিং থেকে একটা একটা স্লিপ নিয়ে নিজের গতিতে রান্না করেন। কোনো বাবুর্চি একটু ধীরে রান্না করলেও ক্যাশিয়ারের কাউন্টার কখনো বন্ধ হয় না!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো রেস্টুরেন্টে দেখেছো ক্যাশিয়ার অর্ডার নিয়ে একটা ছোট টোকেন স্লিপ রান্নাঘরে ঝুলিয়ে দেয়? ভাবো তো, ক্যাশিয়ার নিজেই যদি প্রতিটা খাবার রান্না করে এনে তারপর পরের কাস্টমারের অর্ডার নিত, তবে কী হতো? আজ আমরা জানব বড় বড় অ্যাপগুলো ঠিক ওই টোকেন স্লিপের বুদ্ধি কীভাবে কাজে লাগায়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

Event-Driven Architecture ও Stream Processing ৪টি মৌলিক স্তম্ভের ওপর দাঁড়িয়ে আছে:

1. **Decoupling (প্রডিউসার ও কনজিউমারকে আলাদা করা):**
   অর্ডার গ্রহণকারী সার্ভিস (**Producer**) সরাসরি ইমেইল বা ইনভেন্টরি সার্ভিসকে কল না করে কেবল একটি **Event** তৈরি করে (যেমন `OrderPlaced {order_id: 45, amount: 1200}`) এবং তা একটি **Message Broker / Event Log**-এ জমা দেয়। এরপর ইমেইল, SMS, অ্যানালিটিক্স ও ডেলিভারি সার্ভিসগুলো (**Consumers**) যার যার গতিতে সেই ইভেন্ট পড়ে কাজ করে।
2. **Traditional Queue (RabbitMQ) বনাম Append-Only Event Log (Apache Kafka):**
   - **Message Queue (যেমন RabbitMQ / Redis List):** একজন কনজিউমার মেসেজ পড়ে "Done" বললেই মেসেজটা Queue থেকে মুছে যায়। এটি নির্দিষ্ট কাজের (Task Distribution) জন্য দারুণ।
   - **Distributed Commit Log (যেমন Apache Kafka):** এখানে ইভেন্টগুলো ডিস্কে একটি অপরিবর্তনীয় তালিকা (Append-Only Log) হিসেবে পরপর জমা থাকে এবং প্রতিটি কনজিউমার নিজস্ব **Offset** (পৃষ্ঠা নম্বর) মনে রাখে। ফলে একই ইভেন্ট পেমেন্ট সার্ভিস, অ্যানালিটিক্স এবং AI ফ্রড-ডিটেকশন—সবাই আলাদাভাবে পড়তে পারে, এমনকি কোনো বাগ হলে গতকালকের ইভেন্টগুলো আবার **Replay** করে চালানো যায়!
3. **Delivery Guarantees ও Idempotency (ডাবল-চার্জ ঠেকানোর জাদু):**
   নেটওয়ার্কে প্যাকেট যেকোনো সময় হারাতে পারে। তাই সিস্টেমকে সাধারণত **At-Least-Once Delivery** (অন্তত একবার পৌঁছাবেই, তবে মাঝেমধ্যে একই মেসেজ দুবারও আসতে পারে) মেনে কাজ করতে হয়। এখন প্রশ্ন—একই পেমেন্ট ইভেন্ট দুবার এলে দুবার টাকা কাটা ঠেকাব কীভাবে? উত্তর হলো **Idempotency Key**! প্রতিটি অর্ডারের সাথে একটি অনন্য আইডি (যেমন `tx_88921`) থাকে। কনজিউমার টাকা কাটার আগে চেক করে `tx_88921` আগে প্রসেস হয়েছে কি না—হয়ে থাকলে দ্বিতীয়বার আর টাকা কাটে না, চুপচাপ "Already Processed" বলে দেয়!
4. **Backpressure ও Dead-Letter Queue (DLQ):**
   যদি হঠাৎ কনজিউমারের ক্ষমতার চেয়ে ১০ গুণ বেশি ইভেন্ট আসে, তবে Queue সেই বাড়তি চাপ বাফার করে ধরে রাখে (**Backpressure / Load Leveling**)। আর কোনো একটি মেসেজে যদি ফরম্যাট ভুল থাকে এবং সেটি বারবার ক্র্যাশ করে (**Poison Pill**), তবে ৩–৫ বার চেষ্টার পর সেটিকে একটি আলাদা **Dead-Letter Queue (DLQ)**-এ সরিয়ে রাখা হয়, যাতে একটি নষ্ট মেসেজ পুরো লাইনকে আটকে না দেয়।

```mermaid
flowchart LR
    P["Producer (Order API / ESP Sensor)"] --> LOG["Event Log / Broker (Topics & Partitions)"]
    LOG --> C1["Consumer 1 (Payment + Idempotency Check)"]
    LOG --> C2["Consumer 2 (SMS & Email Notifier)"]
    LOG --> C3["Consumer 3 (Real-Time Analytics)"]
    C1 -->|"Failed after 3 retries"| DLQ["Dead-Letter Queue (Manual Inspection)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক. Little's Law (কিউয়িং থিওরির মূল সমীকরণ)
সিস্টেমে Queue কত বড় হবে বা গড় অপেক্ষার সময় কত হবে, তা মাপার সর্বজনীন সূত্র হলো **Little's Law**:
$$L = \lambda \cdot W$$
এখানে:
- $L$ = সিস্টেমে গড় অপেক্ষমাণ মেসেজের সংখ্যা (Queue Depth)
- $\lambda$ = প্রতি সেকেন্ডে নতুন মেসেজ আসার হার (Arrival Rate, $\text{msg/s}$)
- $W$ = প্রতিটি মেসেজ প্রসেস হতে ও অপেক্ষা করতে গড় সময় (Average Latency, $\text{s}$)

**গাণিতিক উদাহরণ:** যদি প্রতি সেকেন্ডে $\lambda = 2,000$ অর্ডার আসে এবং প্রতিটি অর্ডার প্রসেস হতে গড় সময় লাগে $W = 0.25\text{ s}$, তবে যেকোনো মুহূর্তে সিস্টেমে $L = 2000 \times 0.25 = 500$টি অর্ডার প্রক্রিয়াধীন থাকবে। আর যদি কনজিউমারের প্রসেসিং ক্ষমতা ($\mu$) কখনো $\lambda$-এর চেয়ে কম হয় ($\rho = \frac{\lambda}{\mu} \ge 1$), তবে Queue অসীমভাবে বাড়তে বাড়তে মেমরি শেষ হয়ে যাবে! তাই Kafka-তে **Partitions** বাড়িয়ে একাধিক কনজিউমার সমান্তরালে চালানো হয় যাতে $\mu_{\text{total}} = N_{\text{consumers}} \cdot \mu > \lambda$।

### খ. আর্কিটেকচার ও ব্রোকার তুলনা সারণি

| বৈশিষ্ট্য | Synchronous REST API | Message Queue (RabbitMQ) | Event Stream Log (Apache Kafka) |
| :--- | :--- | :--- | :--- |
| **Coupling** | অত্যন্ত Tight (একটি ডাউন হলে সব ডাউন) | Loose (বাফার হিসেবে কাজ করে) | অত্যন্ত Loose + Multi-Consumer Fan-out |
| **Throughput** | মাঝারি (সার্ভার থ্রেড আটকে থাকে) | উচ্চ (হাজার হাজার msg/s) | অত্যন্ত উচ্চ (লাখো–কোটি msg/s, Sequential Disk I/O) |
| **Event Replay** | অসম্ভব | সম্ভব নয় (পড়ার পর মুছে যায়) | সম্ভব (যেকোনো পুরনো Offset থেকে আবার পড়া যায়) |
| **সেরা ব্যবহার** | তাৎক্ষণিক লগইন/প্রোফাইল রিড | ব্যাকগ্রাউন্ড জব (ইমেইল, PDF তৈরি) | পেমেন্ট লেজার, IoT (`ESP`) টেলিমেট্রি স্ট্রিম, AI পাইপলাইন |

### গ. Python সিমুলেশন: Append-Only Event Log, Idempotent Consumer ও Dead-Letter Queue

```python
class SimpleEventBroker:
    def __init__(self):
        self.log = []          # Append-only immutable event log
        self.dlq = []          # Dead-Letter Queue for poison-pill events

    def publish(self, event):
        offset = len(self.log)
        self.log.append({"offset": offset, "event": event})
        return offset

class IdempotentPaymentConsumer:
    def __init__(self, broker):
        self.broker = broker
        self.offset = 0
        self.processed_keys = set()  # Idempotency store (বাস্তবে Redis / DB Unique Index)
        self.balance_charged = 0

    def poll_and_process(self):
        while self.offset < len(self.broker.log):
            record = self.broker.log[self.offset]
            event = record["event"]
            tx_id = event.get("tx_id")
            amount = event.get("amount")

            # ১. Poison-pill validation (ভুল ডেটা হলে DLQ-তে পাঠানো)
            if not tx_id or not isinstance(amount, (int, float)) or amount <= 0:
                print(f"[Offset {self.offset}] INVALID EVENT -> Sent to DLQ: {event}")
                self.broker.dlq.append(record)
            # ২. Idempotency check (ডাবল চার্জ প্রতিরোধ)
            elif tx_id in self.processed_keys:
                print(f"[Offset {self.offset}] DUPLICATE SKIPPED (Idempotent): {tx_id}")
            else:
                self.processed_keys.add(tx_id)
                self.balance_charged += amount
                print(f"[Offset {self.offset}] CHARGED {amount} BDT for {tx_id} | Total: {self.balance_charged}")

            self.offset += 1

if __name__ == "__main__":
    broker = SimpleEventBroker()
    # একই tx_id দুবার পাঠানো হলো (নেটওয়ার্ক রিট্রাই সিমুলেশন) + ১টি নষ্ট ইভেন্ট
    broker.publish({"tx_id": "TX-101", "amount": 500})
    broker.publish({"tx_id": "TX-101", "amount": 500})  # Duplicate!
    broker.publish({"tx_id": "TX-102", "amount": -99})  # Poison pill!
    broker.publish({"tx_id": "TX-103", "amount": 1200})

    consumer = IdempotentPaymentConsumer(broker)
    consumer.poll_and_process()
    print(f"\nFinal Charged: {consumer.balance_charged} BDT | DLQ Count: {len(broker.dlq)}")
```

### ঘ. Edge Cases ও Failure Modes (বাস্তব ইঞ্জিনিয়ারিং বিপদ)
1. **Out-of-Order Events:** দুটি আলাদা পার্টিশনে যদি `OrderCreated` আর `OrderCancelled` যায়, তবে বাতিল হওয়ার মেসেজ আগে পৌঁছে যেতে পারে! সমাধান: একই `order_id` বা `user_id`-কে **Partition Key** হিসেবে ব্যবহার করা, যাতে একই ইউজারের সব ইভেন্ট সবসময় একই পার্টিশনে ক্রমানুসারে থাকে।
2. **Dual-Write Problem:** ডেটাবেসে অর্ডার সেভ করার পর Kafka-তে ইভেন্ট পাঠানোর ঠিক আগে সার্ভার ক্র্যাশ করলে ডেটাবেস আর ইভেন্ট লগের মধ্যে অমিল হয়ে যায়। সমাধান: **Transactional Outbox Pattern** (একই ACID ট্রানজ্যাকশনে ডেটাবেসের একটা `outbox` টেবিলে ইভেন্ট লেখা, তারপর ব্যাকগ্রাউন্ড ওয়ার্কার দিয়ে ব্রোকারে পাঠানো)।
3. **Consumer Lag Explosion:** কনজিউমার যদি হঠাৎ ধীর হয়ে যায়, তবে `Consumer Lag` (সর্বশেষ ইভেন্ট ও কনজিউমারের বর্তমান Offset-এর পার্থক্য) পাহাড়সমান হয়ে যায়। সমাধান: অটো-স্কেলিং ও Lag মনিটরিং অ্যালার্ট।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | একটি বড় কোম্পানির বিভিন্ন ইঞ্জিনিয়ারিং টিম (পেমেন্ট টিম, নোটিফিকেশন টিম, অ্যানালিটিক্স টিম)। সবাই যদি একে অপরের API-এর ওপর সরাসরি নির্ভরশীল হয়, তবে একটি টিমের ছোট বাগ অন্য সব টিমের কাজে বাধা দেয়। |
| **Dominant Strategy** | **Contract-First Event Schema + Idempotent Consumers:** পরিষ্কার ইভেন্ট ফরম্যাট (যেমন JSON Schema / Protobuf) মেনে আলাদা আলাদা টিম স্বাধীনভাবে কাজ করলে পুরো প্রতিষ্ঠানের গতি কয়েক গুণ বাড়ে। |
| **Red-Ocean / Exploitation Trap** | ছোট স্টার্টআপের প্রথম দিনেই মাত্র ১০০ ইউজারের জন্য বিশাল Kafka ক্লাস্টার বসিয়ে অযথা জটিলতা বাড়ানো (**Resume-Driven Development**)। আগে সাধারণ SQLite/PostgreSQL বা ছোট Queue দিয়ে শুরু করে চাহিদা বাড়লে Kafka-তে যাওয়া উচিত। |
| **Second-Order Effects** | Append-Only Event Log কেবল সিস্টেমকে দ্রুত করে না, বরং পুরো ব্যবসার একটি নিখুঁত অডিট ট্রেইল (Audit Trail) তৈরি করে—যা জালিয়াতি ধরা ও AI মডেল ট্রেইন করার জন্য সোনার খনি! |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে মানুষের প্রতিটি কাজ একটি অপরিবর্তনীয় আমলনামায় (Immutable Append-Only Log) লিপিবদ্ধ হয়—যেখানে কোনো কিছু গোপনে মুছে ফেলা যায় না, কেবল তওবা ও ভালো কাজের মাধ্যমে নতুন সংশোধনী এন্ট্রি যোগ হয়। সফটওয়্যার ইঞ্জিনিয়ারিংয়ের **Event Sourcing ও Immutable Ledger** ধারণাটি যেন সেই অটুট সত্যবাদিতা ও জবাবদিহিতারই একটি প্রযুক্তিগত প্রতিফলন।
* **নৈতিক সীমারেখা (Red Lines):** আর্থিক সিস্টেমে **Idempotency** ও **Audit Log** নিশ্চিত করা কেবল ভালো কোডিং নয়, এটি মানুষের টাকার **আমানত** রক্ষা করার নৈতিক দায়িত্ব। কারও অ্যাকাউন্ট থেকে দুবার টাকা কেটে নেওয়া বা লগ লুকিয়ে রাখা সম্পূর্ণ অনৈতিক।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন সফটওয়্যার বানাই, তখন কি "কোনোমতে চললেই হলো" মানসিকতায় শর্টকাট নিই, নাকি ব্যবহারকারীর ডেটা ও অর্থের আমানত রক্ষা করতে Edge Case-গুলোও যত্ন নিয়ে সামলাই?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** সফটওয়্যারের **Message Queue ও Backpressure** আর ইলেকট্রনিক্সের **Capacitor / Buffer** এবং মানুষের মস্তিষ্কের **Short-Term Memory Buffer**—তিনটিই একই কাজ করে! হঠাৎ বেশি ভোল্টেজ বা তথ্য এলে ক্যাপাসিটর যেমন স্পাইক শোষণ করে সার্কিট বাঁচায়, Message Queue-ও তেমনি হঠাৎ ট্রাফিক স্পাইক শোষণ করে ডেটাবেস বাঁচায়।
* **"What If?" চ্যালেঞ্জ:** ধরো বাংলাদেশের ৫০টি কৃষি খামারের `ESP` সেন্সর প্রতি মিনিটে মাটির আর্দ্রতা পাঠাচ্ছে, কিন্তু গ্রামের ইন্টারনেট ২ ঘণ্টা পরপর চলে যায়। তুমি কীভাবে `ESP`-এর ভেতর একটি ছোট Local Ring-Buffer Queue ও Idempotency Timestamp ডিজাইন করবে, যাতে ইন্টারনেট ফিরে এলে একটিও ডেটা না হারিয়ে এবং ডুপ্লিকেট না হয়ে সার্ভারে পৌঁছে যায়?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট — Synchronous বনাম Queue সিমুলেশন):**
   - বাড়ির ২ জন সদস্যকে নিয়ে একটা ৫ মিনিটের খেলা খেলো। একজন হবে "ক্যাশিয়ার" (Producer), আরেকজন "বাবুর্চি" (Consumer)।
   - **রাউন্ড ১ (Synchronous):** ক্যাশিয়ার একটি কাগজে "বিরিয়ানি" লিখে বাবুর্চিকে দেবে এবং বাবুর্চি পুরো ১০ সেকেন্ড গুনে খাবার বানানো শেষ না করা পর্যন্ত পরের কাগজ লিখবে না। দেখো ১ মিনিটে কয়টি অর্ডার নেওয়া যায়।
   - **রাউন্ড ২ (Message Queue):** এবার ক্যাশিয়ার প্রতি ২ সেকেন্ডে একটা করে টোকেন টেবিলের লাইনে সাজিয়ে রাখবে, আর বাবুর্চি নিজের গতিতে একটা একটা তুলে কাজ করবে। দেখো ক্যাশিয়ারের গতি কীভাবে বাবুর্চির গতি থেকে সম্পূর্ণ মুক্ত হয়ে গেল!
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python কোডটি রান করো এবং দ্বিতীয় আরেকটি কনজিউমার (`AnalyticsConsumer`) যোগ করো যে একই `broker.log` থেকে শুরু (`offset = 0`) থেকে পড়ে মোট সফল লেনদেনের গড় হিসাব করবে। দেখবে কীভাবে একটি Event Log থেকে একাধিক কনজিউমার স্বাধীনভাবে কাজ করে!
3. **PhD+ (Research & Invention):**
   - Jay Kreps-এর বিখ্যাত প্রবন্ধ **"The Log: What every software engineer should know about real-time data's unifying abstraction"**-এর মূল ধারণাগুলো পড়ে ব্যাখ্যা করো কেন Distributed Database Replication এবং Event Streaming আসলে একই গাণিতিক সমস্যার দুটি রূপ।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. একটি অনলাইন অর্ডার সিস্টেমে ইমেইল বা SMS পাঠানো কেন Synchronous API কলের বদলে Message Queue-এর মাধ্যমে করা উচিত?
2. **At-Least-Once Delivery** সিস্টেমে **Idempotency Key** না থাকলে কী ভয়াবহ সমস্যা হতে পারে?
3. **RabbitMQ (Queue)** এবং **Apache Kafka (Append-Only Log)**-এর মধ্যে প্রধান পার্থক্য কী?
4. **Dead-Letter Queue (DLQ)** কেন ব্যবহার করা হয়?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (রেস্টুরেন্টের টোকেন স্লিপ দিয়ে Message Queue ও Backpressure বোঝাতে পারি)।
- [ ] `Append-Only Log`, `Little's Law`, `Idempotency` এবং `DLQ` বুঝেছি।
- [ ] `Game Theory` ও নৈতিক সীমারেখা (আমানত ও অডিট ট্রেইল) বিশ্লেষণ করেছি।
- [ ] ৳০ হোম এক্সপেরিমেন্ট বা Python সিমুলেশন সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 12: Database Internals, B-Trees ও ACID](../12-database-internals-b-trees-and-acid-transactions/lesson-12-database-internals-btrees-indexing-and-acid-transactions.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 14 (আসছে)` |
