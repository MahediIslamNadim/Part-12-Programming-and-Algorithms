# Lesson 16: Regex, Finite Automata (FSM), Parsers ও AST — কম্পিউটার কীভাবে এক সেকেন্ডে লাখো লাইন টেক্সট ও কোড পড়ে বোঝে?

> **এক লাইনের সারসংক্ষেপ:** তোমার ফোনে ইমেইল বা ফোন নম্বর ভুল হলে সাথে সাথে লাল দাগ দেখায় `Regex` (যার পেছনে চলে `Finite Automata`), আর তোমার লেখা `Python` বা `C++` কোডকে কম্পিউটার `Lexer` দিয়ে শব্দে ভেঙে `Parser`-এর সাহায্যে একটি `AST (Abstract Syntax Tree)` বানিয়ে বোঝে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **পার্ট (Part)** | Part 12: Programming & Algorithms (Zero to Mastery) |
| **লেসন নম্বর** | Lesson 16 |
| **লেভেল** | Zero-Level থেকে Theoretical CS ও Practical Parsing |
| **সময় লাগবে** | ৩৫–৪৫ মিনিট |
| **পূর্বশর্ত (Prerequisites)** | Lesson 03 (Loops), Lesson 07 (Recursion ও Big-O), Lesson 11 (Compilers ও Interpreters) |
| **কোর কনসেপ্ট** | `Regular Expressions (Regex)`, `DFA`, `NFA`, `ReDoS (Catastrophic Backtracking)`, `Lexer / Tokenizer`, `Recursive Descent Parser`, `Abstract Syntax Tree (AST)` |

---

## ১. The Hook (কৌতূহলের ঝাঁকুনি)

কখনো ভেবেছ—তুমি যখন কোনো ওয়েবসাইটে নিজের ফোন নম্বর `01712345678` বা ইমেইল `nadim@example.com` টাইপ করো, একটা অক্ষর বাদ পড়লেই ওয়েবসাইটটি মিলিসেকেন্ডের মধ্যে ধরে ফেলে *"Invalid Email!"*? আবার ধরো, তুমি একটা ১০ লাখ লাইনের সার্ভার লগ ফাইল থেকে শুধু সেই লাইনগুলো খুঁজতে চাও যেগুলোতে `"ERROR"` আছে এবং একটা আইপি অ্যাড্রেস আছে—`grep` কমান্ড চাপার সাথে সাথেই আধা সেকেন্ডে সব বেরিয়ে আসে!

অন্যদিকে, তুমি যখন Python-এ লেখো `result = 2 + 3 * 4`, কম্পিউটার কীভাবে জানে যে আগে `3 * 4 = 12` করতে হবে, তারপর `2 + 12 = 14`? আগে `2 + 3 = 5` করে তারপর `5 * 4 = 20` করে না কেন?

এর পেছনে কোনো জাদু নেই—আছে কম্পিউটার সায়েন্সের সবচেয়ে সুন্দর ও শক্তিশালী তিনটি যন্ত্র: **Finite Automata (সসীম স্বয়ংক্রিয় যন্ত্র)**, **Regular Expressions (Regex)** এবং **Parsers + Abstract Syntax Tree (AST)**। আজ আমরা একদম শূন্য থেকে দেখব কীভাবে মাত্র কয়েক ডজন লাইন Python কোডে নিজের একটি মিনি ক্যালকুলেটর-পার্সার এবং Regex ইঞ্জিনের মূল রহস্য বানানো যায়!

### প্রচলিত ভুল ধারণা (Common Myth vs Reality)

- **ভুল ধারণা (Myth):** *"Regex হলো হিজিবিজি কিছু চিহ্নের মুখস্থ বিদ্যা, আর এটা দিয়ে HTML বা যেকোনো কোড পুরোপুরি পার্স করা যায়।"*
- **বাস্তবতা (Reality):** Regex আসলে একটি গাণিতিক স্টেট মেশিন (`Finite Automaton`)। এটি `Regular Language` (ফোন নম্বর, ইমেইল, লগ প্যাটার্ন) খুঁজতে অবিশ্বাস্য দ্রুত, কিন্তু নেস্টেড ব্র্যাকেট বা HTML/কোড পার্স করতে পারে না (কারণ `Finite Automaton`-এর অসীম মেমরি বা স্ট্যাক নেই)। নেস্টেড কোডের জন্য লাগে `Context-Free Grammar` এবং **Parser + AST**।

---

## ২. ELI5 গল্প + Mentor Read-Aloud Script

### সহজ গল্পে কয়েন মেশিন আর ব্যাকরণ শিক্ষক

১. **Finite Automaton (চায়ের ভেন্ডিং মেশিন):** ধরো, একটা চায়ের মেশিনে ১০ টাকা দিলে চা বের হয়। মেশিনটির মাত্র ৩টি অবস্থা (`State`) আছে: `০ টাকা`, `৫ টাকা`, এবং `১০ টাকা (চা রেডি!)`। তুমি যখন ৫ টাকার কয়েন দাও, মেশিন `০` থেকে `৫` অবস্থায় যায়। আরেকটা ৫ টাকার কয়েন দিলে `১০` অবস্থায় গিয়ে চা দেয়। মেশিনটির কিন্তু পুরোনো ইতিহাস মনে রাখার দরকার নেই—সে শুধু জানে সে এখন কোন স্টেটে আছে আর পরের ইনপুট কী এলো! **Regex** ঠিক এইরকম একটি অদৃশ্য কয়েন-মেশিন (`DFA/NFA`), যা প্রতিটি অক্ষর (`Character`) পড়ে এক স্টেট থেকে আরেক স্টেটে লাফ দেয়। শেষ অক্ষরে যদি `Accept` স্টেটে পৌঁছায়, তবে ম্যাচ সফল!

২. **Lexer + Parser + AST (বাক্য বিশ্লেষণকারী শিক্ষক):** এবার ধরো, তুমি একটা বাক্য লিখলে: *"নাদিম লাল আম খায়।"*
   - প্রথমে **Lexer (Tokenizer)** বাক্যটাকে অর্থবহ টুকরো বা টোকেনে ভাঙে: `[নাদিম (কর্তা)]`, `[লাল (বিশেষণ)]`, `[আম (কর্ম)]`, `[খায় (ক্রিয়া)]`।
   - এরপর **Parser** দেখে ব্যাকরণের নিয়ম ঠিক আছে কি না এবং একটা **পারিবারিক গাছ বা Tree (AST)** আঁকে—যেখানে `খায়` হলো মূল কাণ্ড, আর তার ডালপালায় আছে `নাদিম` এবং `লাল আম`।
   - কম্পিউটার যখন `2 + 3 * 4` পড়ে, তখন Parser গুণ (`*`)-কে গাছের নিচে রাখে (আগে হিসাব হবে) আর যোগ (`+`)-কে ওপরে রাখে (পরে হিসাব হবে)। ফলে ভুল হওয়ার কোনো সুযোগই থাকে না!

### Mentor Read-Aloud Script (মেন্টরের কণ্ঠে)

> "প্রোগ্রামিং শেখার শুরুতে অনেকেই Regex দেখলে ভয় পেয়ে যায়—মনে হয় কেউ বুঝি কিবোর্ডের ওপর মাথা ঠুকে চিহ্নগুলো লিখেছে! কিন্তু একবার যখন বুঝবে প্রতিটি Regex আসলে একটা ছোট্ট স্টেট মেশিন, তখন পুরো বিষয়টা পানির মতো পরিষ্কার হয়ে যাবে। আর তুমি যখন নিজের হাতে একটা ছোট্ট Parser আর AST বানাবে, তখন তোমার চোখের সামনে থেকে 'কম্পাইলার কীভাবে কাজ করে' সেই পর্দাটা সরে যাবে। তুমি শুধু কোড লেখার ইউজার থাকবে না—তুমি নিজেই নতুন ছোট্ট প্রোগ্রামিং ল্যাঙ্গুয়েজ বা কমান্ড ল্যাঙ্গুয়েজ বানাতে পারবে!"

---

## ৩. First Principles Breakdown (মৌলিক কম্পিউটার সায়েন্স ব্যবচ্ছেদ)

### ক. Chomsky Hierarchy: কেন Regex সব কিছু পার্স করতে পারে না?

ভাষাবিজ্ঞানী ও কম্পিউটার বিজ্ঞানী নোয়াম চমস্কি (Noam Chomsky) দেখিয়েছিলেন, ভাষার জটিলতার স্তর আছে:
1. **Regular Languages (স্তর ৩):** এগুলো মেমরি ছাড়াই চেনা যায়—শুধু `Finite Automaton (DFA/NFA)` যথেষ্ট। উদাহরণ: বাংলাদেশের মোবাইল নম্বর `^(\+88)?01[3-9]\d{8}$`, হেক্স কালার `#FF5733`।
2. **Context-Free Languages (স্তর ২):** যেখানে ভেতরে ভেতরে অসীম গভীরতায় ব্র্যাকেট বা ট্যাগ থাকতে পারে, যেমন `((2 + 3) * (4 - 1))` বা `<div><div>...</div></div>`। কতগুলো `(` খোলা হয়েছে তা গুনতে একটি **Stack** মেমরি লাগে—যা `Pushdown Automaton` বা **Parser** করে।

### খ. DFA বনাম NFA এবং ReDoS (Catastrophic Backtracking)

একটি Regex ইঞ্জিন মূলত দুইভাবে চলে:
- **DFA (Deterministic Finite Automaton):** প্রতিটি স্টেটে একটি অক্ষরের জন্য ঠিক একটিই রাস্তা। ফলে এটি কখনো পিছু হটে না (**$O(n)$ গ্যারান্টেড সময়**—যেমন Go-র `regexp` বা Rust-এর `regex` ক্রেট)।
- **Backtracking NFA:** এটি এক রাস্তায় গিয়ে না মিললে পেছনে ফিরে (`Backtrack`) অন্য রাস্তা চেষ্টা করে। Python-এর ডিফল্ট `re` এবং JavaScript-এর Regex ইঞ্জিন Backtracking NFA ব্যবহার করে। এর বিপদ হলো: খারাপভাবে লেখা একটি Regex (যেমন `(a+)+b`) এর বিপরীতে `"aaaaaaaaaaaaaaaaaaaaaaaaac"` দিলে এটি **$O(2^n)$** সময়ে সার্ভারের CPU ১০০% করে হ্যাং করে দিতে পারে! একেই বলে **ReDoS (Regular Expression Denial of Service)**—যার কারণে ২০১৯ সালে Cloudflare-এর মতো বিশাল নেটওয়ার্ক কিছুক্ষণের জন্য ডাউন হয়ে গিয়েছিল!

### গ. কোড বোঝার ৩ ধাপ: Lexer $\rightarrow$ Parser $\rightarrow$ AST

```mermaid
flowchart LR
    A["কাঁচা টেক্সট (Raw Source: '2 + 3 * 4')"] --> B["Lexer / Tokenizer (শব্দে ভাঙা)"]
    B --> C["Token Stream (NUM:2, PLUS, NUM:3, MUL, NUM:4)"]
    C --> D["Parser (Grammar অনুযায়ী সাজানো)"]
    D --> E["AST (Abstract Syntax Tree)"]
    E --> F["Evaluator / Compiler (ফলাফল: 14)"]
```

---

## ৪. Deep Math, Science & Engineering Layer

### ক. DFA-এর গাণিতিক সংজ্ঞা (5-Tuple)

একটি Deterministic Finite Automaton (DFA) গাণিতিকভাবে ৫টি উপাদানের একটি সেট $M = (Q, \Sigma, \delta, q_0, F)$:
- $Q$ = সসীম সংখ্যক স্টেটের সেট (Finite States)
- $\Sigma$ = ইনপুট বর্ণমালা (Input Alphabet, যেমন `{'0', '1', ..., '9'}`)
- $\delta : Q \times \Sigma \to Q$ = ট্রানজিশন ফাংশন (বর্তমান স্টেট + ইনপুট $\to$ পরবর্তী স্টেট)
- $q_0 \in Q$ = শুরুর স্টেট (Start State)
- $F \subseteq Q$ = গ্রহণযোগ্য স্টেটের সেট (Accept States)

যদি ইনপুট স্ট্রিংয়ের দৈর্ঘ্য $n$ হয়, তবে একটি DFA-এর সময় জটিলতা (Time Complexity) সর্বদা:
$$T_{\text{DFA}}(n) = O(n)$$
এবং স্পেস জটিলতা $O(1)$ (শুধু বর্তমান স্টেট মনে রাখতে হয়)।

### খ. Context-Free Grammar (BNF ফর্মে ক্যালকুলেটর ব্যাকরণ)

অপারেটর প্রেসিডেন্স (`*` ও `/` আগে, `+` ও `-` পরে) নিশ্চিত করতে আমরা ব্যাকরণকে স্তরে স্তরে সাজাই:
- `Expr   ::= Term (('+' | '-') Term)*`
- `Term   ::= Factor (('*' | '/') Factor)*`
- `Factor ::= NUMBER | '(' Expr ')'`

খেয়াল করো: `Factor` সবচেয়ে ভেতরে (সর্বোচ্চ অগ্রাধিকার), তার ওপর `Term` (গুণ/ভাগ), আর সবচেয়ে ওপরে `Expr` (যোগ/বিয়োগ)।

### গ. Runnable Python কোড: শূন্য থেকে নিজের Lexer + Recursive Descent Parser + AST Evaluator

এই মাত্র ৬৫ লাইনের Python কোডে কোনো `eval()` ছাড়াই নিজের গাণিতিক ভাষা পার্স ও রান করা যায়:

```python
import re

# 1. LEXER (Tokenizer)
TOKEN_SPEC = [
    ("NUM",    r"\d+(\.\d+)?"),
    ("PLUS",   r"\+"),
    ("MINUS",  r"-"),
    ("MUL",    r"\*"),
    ("DIV",    r"/"),
    ("LPAREN", r"\("),
    ("RPAREN", r"\)"),
    ("SKIP",   r"\s+"),
]
TOKEN_REGEX = "|".join(f"(?P<{name}>{pattern})" for name, pattern in TOKEN_SPEC)

def tokenize(text: str):
    tokens = []
    for match in re.finditer(TOKEN_REGEX, text):
        kind = match.lastgroup
        val = match.group()
        if kind != "SKIP":
            tokens.append((kind, float(val) if kind == "NUM" else val))
    return tokens

# 2. AST NODES
class NumNode:
    def __init__(self, value): self.value = value
    def eval(self): return self.value
    def __repr__(self): return f"Num({self.value})"

class BinOpNode:
    def __init__(self, left, op, right):
        self.left, self.op, self.right = left, op, right
    def eval(self):
        l, r = self.left.eval(), self.right.eval()
        if self.op == "+": return l + r
        if self.op == "-": return l - r
        if self.op == "*": return l * r
        if self.op == "/": return l / r
    def __repr__(self): return f"BinOp({self.left}, '{self.op}', {self.right})"

# 3. RECURSIVE DESCENT PARSER
class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def peek(self):
        return self.tokens[self.pos] if self.pos < len(self.tokens) else (None, None)

    def eat(self, expected_kind):
        kind, val = self.peek()
        if kind != expected_kind:
            raise SyntaxError(f"Expected {expected_kind}, got {kind}")
        self.pos += 1
        return val

    def parse_expr(self):
        node = self.parse_term()
        while self.peek()[0] in ("PLUS", "MINUS"):
            op = self.eat(self.peek()[0])
            node = BinOpNode(node, op, self.parse_term())
        return node

    def parse_term(self):
        node = self.parse_factor()
        while self.peek()[0] in ("MUL", "DIV"):
            op = self.eat(self.peek()[0])
            node = BinOpNode(node, op, self.parse_factor())
        return node

    def parse_factor(self):
        kind, _ = self.peek()
        if kind == "NUM":
            return NumNode(self.eat("NUM"))
        if kind == "LPAREN":
            self.eat("LPAREN")
            node = self.parse_expr()
            self.eat("RPAREN")
            return node
        raise SyntaxError(f"Unexpected token: {kind}")

if __name__ == "__main__":
    expr = "2 + 3 * (4 + 6) / 2"
    tokens = tokenize(expr)
    ast = Parser(tokens).parse_expr()
    print("Tokens:", tokens)
    print("AST   :", ast)
    print("Result:", ast.eval())  # Output: 17.0
```

### ঘ. তুলনামূলক ছক (Comparison Table)

| প্রযুক্তি | গাণিতিক ভিত্তি | সময় জটিলতা | কোথায় ব্যবহার করবে? | সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- | :--- |
| **DFA Regex (RE2 / Rust)** | Deterministic Automaton | সর্বদা $O(n)$ | লগ সার্চ, ফায়ারওয়াল, ইউজার ইনপুট ভ্যালিডেশন | Backreference সাপোর্ট করে না |
| **Backtracking Regex (Python `re`)** | Nondeterministic Automaton | গড়ে $O(n)$, বাজে ক্ষেত্রে $O(2^n)$ | জটিল টেক্সট এক্সট্র্যাকশন ও Backreference | `ReDoS` অ্যাটাকের ঝুঁকি থাকে |
| **Recursive Descent Parser** | Context-Free Grammar | $O(n)$ (LL(1) হলে) | প্রোগ্রামিং ল্যাঙ্গুয়েজ, JSON, SQL, `ESP` কমান্ড পার্সার | Left-Recursion সরাসরি লেখা যায় না |
| **PEG / Parser Generators (ANTLR)** | Parsing Expression Grammar | $O(n)$ (Packrat মেমোইজেশনসহ) | বড় কম্পাইলার ও ইন্ডাস্ট্রিয়াল DSL | বাড়তি মেমরি ও টুলচেইন লাগে |

### ঙ. Edge Cases & Failure Modes (বাস্তব ব্যর্থতার ধরন)

1. **ReDoS (Evil Regex):** কখনোই নেস্টেড কোয়ান্টিফায়ার (যেমন `(a+)+`, `(a|aa)+`, `([a-zA-Z]+)*`) লিখবে না। ইউজারের দেওয়া আনট্রাস্টেড স্ট্রিংয়ে এরকম Regex চালালে একটাই HTTP রিকোয়েস্ট তোমার পুরো সার্ভার ফ্রিজ করে দিতে পারে!
2. **ESP-তে ভারী Regex বনাম হালকা FSM:** একটি `ESP` মাইক্রোকন্ট্রোলারে RAM খুবই কম। সেখানে সিরিয়াল (`UART`) বা `MQTT` কমান্ড পার্স করতে ভারী Regex লাইব্রেরি ব্যবহার করলে মেমরি শেষ হয়ে ক্র্যাশ করতে পারে—এর বদলে ১০ লাইনের একটি `switch-case` Finite State Machine (FSM) চালালে শূন্য হিপ অ্যালোকেশনে (Zero Heap Allocation) মিলিসেকেন্ডে কাজ হয়।
3. **Stack Overflow in Deeply Nested Input:** তোমার Recursive Descent Parser-এ কেউ যদি `((((...১০০০০ বার...))))` পাঠায়, তবে Python-এর রিকার্শন লিমিট ভেঙে `RecursionError` হবে। প্রোডাকশন পার্সারে সবসময় `max_depth` (যেমন `max_depth = 64`) চেক রাখা বাধ্যতামূলক।

---

## ৫. Game Theory & World Lens (গেম থিওরি ও বাস্তব দুনিয়ার দৃষ্টিভঙ্গি)

| কনসেপ্ট | গেম থিওরি / কৌশলগত লেন্স | বাস্তব দুনিয়ার প্রয়োগ |
| :--- | :--- | :--- |
| **ReDoS (Asymmetric Attack)** | **Asymmetric Cost Game:** আক্রমণকারীর খরচ ১ কিলোবাইট টেক্সট পাঠানো, আর ডিফেন্ডারের খরচ ১০০% CPU লক হয়ে যাওয়া। | আধুনিক ওয়েব অ্যাপ ও API-তে `RE2` (Linear-Time Regex) অথবা স্ট্রিং লেন্থ লিমিট দিয়ে এই অ্যাসিমেট্রি বন্ধ করা হয়। |
| **AST & Formal Grammar** | **Common Knowledge / Zero Ambiguity:** দুটি পক্ষের মধ্যে অস্পষ্টতা (Ambiguity) দূর করলে গেম বা প্রোটোকল ভাঙার সুযোগ কমে। | প্রোগ্রামিং ল্যাঙ্গুয়েজ, JSON API এবং স্মার্ট কন্ট্রাক্টে কঠোর ব্যাকরণ থাকায় দুনিয়ার যেকোনো মেশিন একই অর্থ বোঝে। |
| **Finite State Machine** | **Bounded Rationality:** অসীম ইতিহাস মনে না রেখে কেবল বর্তমান গুরুত্বপূর্ণ অবস্থা (`State`) ট্র্যাক করে দ্রুত সিদ্ধান্ত নেওয়া। | ট্র্যাফিক লাইট, এটিএম মেশিন, ড্রোন ফ্লাইট মোড (`IDLE -> ARMED -> FLYING -> RTL`)—সবই FSM দিয়ে চলে। |

---

## ৬. Ethical & Moral Anchor (ধার্মিকতা ও নৈতিকতার ভিত্তি)

ভাষার স্পষ্টতা ও সত্যতা ইসলাম ও মানবিক নৈতিকতার মূল স্তম্ভ (**Qawlan Sadida — স্পষ্ট ও সঠিক কথা বলা**)।
- **ইনপুট ভ্যালিডেশন হলো আমানত:** তুমি যখন কোনো ফিনটেক, হাসপাতাল বা সরকারি পোর্টালের কোড লিখছ, তখন ভুল Regex বা অসুরক্ষিত `eval()` ব্যবহার না করে নিরাপদ Parser ও Linear-Time ভ্যালিডেশন লেখা তোমার পেশাগত আমানত। একটা অসাবধানী `eval()` ব্যবহারের কারণে হাজারো মানুষের ডেটা চুরি হতে পারে।
- **নৈতিক অডিটিং:** ReDoS-এর দুর্বলতা জেনে কখনোই কারও সার্ভার ডাউন করার জন্য এটি অপব্যবহার কোরো না; বরং নিজের ও ওপেন-সোর্স প্রজেক্টের নিরাপত্তার জন্য (Blue Team হিসেবে) এটি ব্যবহার করো।

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis

চলো ভিন্ন ৩টি দুনিয়াকে যুক্ত করি:
1. **জীববিজ্ঞান ও DNA প্যাটার্ন (Bioinformatics):** বিজ্ঞানীরা যখন মানুষের ৩ বিলিয়ন অক্ষরের DNA (`A, T, C, G`) থেকে নির্দিষ্ট জিন বা রোগের মিউটেশন খোঁজেন, তখন তারা এই **Finite Automata** এবং স্ট্রিং-ম্যাচিং অ্যালগরিদম (যেমন Aho-Corasick) ব্যবহার করেন!
2. **ইলেকট্রনিক্স ও হার্ডওয়্যার (Part 07 সংযোগ):** তোমার `ESP` চিপের ভেতরে যে `UART` বা `I2C` প্রোটোকল চলে, কিংবা FPGA-তে যে ডিজিটাল সার্কিট বানানো হয়, তার মূল ভিত্তিও কিন্তু এই একই **Finite State Machine (FSM)**!
3. **AI ও LLM Tokenization (Part 15 সংযোগ):** আধুনিক LLM (যেমন GPT বা Gemini)-ও সরাসরি কাঁচা টেক্সট পড়ে না—প্রথমে একটি **Regex-ভিত্তিক Pre-Tokenizer + BPE (Byte Pair Encoding)** দিয়ে টেক্সটকে টোকেনে ভাঙে!

---

## ৮. Build-from-Scratch Challenge + ৳০ Home Experiment + Feynman Test

### ৳০ হোম এক্সপেরিমেন্ট: কাগজ-কলমে নিজের Finite Automaton (FSM) গেম

**উপকরণ:** এক টুকরো কাগজ, কলম এবং একটি কয়েন (বা বোতাম)। খরচ: **৳০**।

**ধাপসমূহ:**
1. কাগজে ৩টি গোল বৃত্ত আঁকো এবং নাম দাও: `S0` (শুরু), `S1`, এবং `S2` (এটার চারপাশে ডাবল বৃত্ত আঁকো—এটাই জয়ী/Accept স্টেট)।
2. তীরচিহ্ন (`Arrow`) আঁকো:
   - `S0` থেকে `a` পেলে `S1`-এ যাবে; `b` পেলে `S0`-তেই থাকবে।
   - `S1` থেকে `b` পেলে `S2`-এ যাবে; `a` পেলে `S1`-তেই থাকবে।
   - `S2` থেকে `a` পেলে `S1`-এ যাবে; `b` পেলে `S0`-তে যাবে।
3. এবার কয়েনটা `S0`-তে রাখো। তোমার বন্ধুকে বলো `a` আর `b` দিয়ে যেকোনো একটি শব্দ বলতে (যেমন `"bbaab"` বা `"abab"`)। প্রতিটি অক্ষর শুনে কয়েনটা তীরচিহ্ন ধরে সরাও।
4. **পর্যবেক্ষণ:** শব্দটা শেষ হওয়ার পর কয়েনটা কেবল তখনই `S2` (ডাবল বৃত্ত)-এ থাকবে যখন শব্দটার শেষ দুটি অক্ষর `"ab"`! তুমি কোনো কম্পিউটার ছাড়াই হাতে-কলমে `.*ab$` Regex-এর একটি **DFA** চালিয়ে দেখালে!

### মিনি প্রজেক্ট চ্যালেঞ্জ (Coding)
1. ওপরের Python Parser-টিতে পাওয়ার অপারেটর `^` (যেমন `2 ^ 3 = 8`) এবং নেগেটিভ সংখ্যা (যেমন `-5 + 3`) সাপোর্ট যোগ করো।
2. বাংলাদেশের মোবাইল নম্বর (`013` থেকে `019` দিয়ে শুরু, মোট ১১ ডিজিট, সামনে অপশনাল `+88`) যাচাই করার জন্য একটি নিরাপদ, ReDoS-মুক্ত Regex লেখো এবং ১০টি সঠিক ও ভুল নম্বরের ওপর পরীক্ষা করো।

### Feynman Test (নিজেকে পরীক্ষা করো)
একজন নন-প্রোগ্রামার বন্ধুকে ১ মিনিটে বোঝাও:
> *"Regex দিয়ে ফোন নম্বর চেক করা যায়, কিন্তু পুরো HTML ওয়েবপেজ বা ব্র্যাকেট-ভরা অঙ্ক পার্স করতে Parser + AST লাগে কেন?"*
যদি তুমি "মেমরি ছাড়া কয়েন-মেশিন (FSM)" বনাম "ব্র্যাকেট গোনার স্ট্যাক ও পারিবারিক গাছ (AST)" দিয়ে সহজ ভাষায় বোঝাতে পারো, তবেই তোমার শেখা সম্পূর্ণ!

---

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

1. একটি DFA-এর সময় জটিলতা (Time Complexity) কত? এটি কখনো `ReDoS`-এ পড়ে না কেন?
2. `2 + 3 * 4` এক্সপ্রেশনের **AST (Abstract Syntax Tree)**-তে কোন অপারেটরটি গাছের একদম ওপরে (`Root`) থাকবে?
3. **Lexer (Tokenizer)** এবং **Parser**-এর মধ্যে মূল পার্থক্য কী?
4. `(a+)+b` ধরনের Regex-কে কেন "Evil Regex" বলা হয়?
5. একটি `ESP` মাইক্রোকন্ট্রোলারে সেন্সর কমান্ড পার্স করার জন্য ভারী Regex-এর বদলে সাধারণ Finite State Machine (FSM) ব্যবহার করা ভালো কেন?

<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

1. DFA-এর সময় জটিলতা সর্বদা $O(n)$ (স্ট্রিংয়ের দৈর্ঘ্যের সমানুপাতিক)। কারণ প্রতিটি স্টেটে প্রতিটি অক্ষরের জন্য একটাই নির্দিষ্ট রাস্তা থাকে, তাই এটি কখনো পেছনে ফিরে (Backtrack) যায় না।
2. `+` (যোগ) অপারেটরটি গাছের একদম ওপরে (Root) থাকবে, আর `3 * 4` থাকবে তার ডান দিকের শাখায়, যাতে আগে গুণ হয়ে পরে যোগ হয়।
3. **Lexer** কাঁচা অক্ষরগুলোকে অর্থবহ শব্দ বা টোকেনে (`NUM`, `PLUS`, `LPAREN`) ভাঙে, আর **Parser** সেই টোকেনগুলোর ব্যাকরণগত সম্পর্ক বুঝে একটি ট্রি (`AST`) তৈরি করে।
4. কারণ ব্যাকট্র্যাকিং NFA ইঞ্জিনে যখন মিল না পায় (যেমন অনেকগুলো `a`-এর পর `c`), তখন ভেতরের ও বাইরের `+` মিলে সূচকীয় ($O(2^n)$) সংখ্যক কম্বিনেশন চেষ্টা করে CPU হ্যাং করে দেয়।
5. কারণ `ESP`-র RAM ও CPU সীমিত; FSM-এ কোনো ডাইনামিক মেমরি (Heap) লাগে না এবং এটি ফিক্সড $O(1)$ মেমরিতে বিদ্যুৎগতিতে চলে।

</details>

---

## ১০. Mastery Checklist ও Navigation

### Mastery Checklist
- [ ] আমি জানি **Regex** আসলে কীভাবে **DFA/NFA Finite Automaton** হিসেবে কাজ করে।
- [ ] আমি জানি **ReDoS** কী এবং কীভাবে নেস্টেড কোয়ান্টিফায়ার এড়িয়ে নিরাপদ Regex লিখতে হয়।
- [ ] আমি **Lexer**, **Parser** এবং **AST (Abstract Syntax Tree)**-এর ভূমিকা আলাদা করে ব্যাখ্যা করতে পারি।
- [ ] আমি `eval()` ছাড়াই Python-এ একটি ছোট্ট **Recursive Descent Parser** চালিয়ে দেখেছি।
- [ ] আমি কাগজ-কলমে ৳০ DFA এক্সপেরিমেন্ট ও Feynman Test সম্পন্ন করেছি।

### Navigation

| পূর্ববর্তী লেসন | বর্তমান লেসন | মাস্টার ইনডেক্স |
| :--- | :--- | :--- |
| [Lesson 15: CRDTs, Operational Transformation ও Local-First Software](../15-crdts-operational-transformation-and-local-first-software/lesson-15-crdts-operational-transformation-and-local-first-software.md) | **Lesson 16: Regex, Finite Automata, Parsers ও AST** | [Part-00 Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) |
