# Marius 嘅 Rust 進度小抄

更新：2026-12-13（第 4 週：完成 Vec、HashMap 同 Result）

## 你已經完成

- **第 1 週：基本語法** — 變數、`mut`、shadowing、基本型別、函數、`if`、`loop`、`for`
  - 溫度轉換、每 5°C 列到 40°C、平均分計算
  - 猜數字遊戲：答案 30，用咗 8 次猜中
- **第 2 週：Ownership** — move、clone、borrowing、mutable borrowing、slices
- **第 3 週：struct、enum 同 `Option`** — `Rectangle`、`impl`、`area()`、`perimeter()`、`Message` enum、`match`、`if let`、`Some`/`None`
- **第 4 週（進行中）：集合同錯誤處理** — 已完成 `Vec`、`HashMap`、`Result`；`String` 已喺練習中用過，下一步可補正式一課或開始第 5 週

## 最值得記住嘅 10 點

### 1. `mut` 同 shadowing 唔同
`mut` 係改同一個變數嘅值，型別唔可以變；shadowing 係用同一個名重新 `let`，可以轉型別。

```rust
let label = "  Rust  ";
let label = label.trim().len(); // 而家係數字 4
```

### 2. Iterator 順序：先 `rev()`，後 `step_by()`
呢個係你親身撞過嘅 error，值得記低：

```rust
for celsius in (0..=40).rev().step_by(5) { /* 40, 35, ..., 0 */ }
```

### 3. Move 之後，原變數唔可以用
`String` 冇 `Copy`，`let s2 = s1;` 係將 ownership 交畀 `s2`，再用 `s1` 就會出現 `borrow of moved value`。整數係 `Copy`，所以複製完原變數仲用得。

### 4. 借用好過 clone（通常）
- `&s1`：不可變借用，可以同時有多個讀者，ownership 唔變，唔使複製。
- `&mut s1`：可變借用，同一時間只可以有一個，期間唔可以有其他借用。
- `clone()`：真係複製一份，有成本，只喺真係需要兩份時先用。

### 5. Slice 同 struct method 都係借用
```rust
let numbers = [10, 20, 30, 40, 50];
let middle = &numbers[1..4]; // [20, 30, 40]，唔包括 index 4
let tail = &numbers[2..];    // [30, 40, 50]
```

```rust
impl Rectangle {
    fn area(&self) -> u32 { self.width * self.height }
}
```
`&self` 代表 method 只係借用個 struct，唔會攞走 ownership——同你學嘅 borrowing 係同一個概念。

### 6. Enum 表達幾種可能，`match` 處理晒
每個 variant 可以帶唔同資料，`match` 必須處理所有 variant，漏咗編譯器會提醒。

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
    Resize(u32, u32),
}

match message {
    Message::Quit => println!("退出"),
    Message::Move { x, y } => println!("移動到 ({x}, {y})"),
    Message::Write(text) => println!("寫入：{text}"),
    Message::ChangeColor(r, g, b) => println!("改顏色：RGB({r}, {g}, {b})"),
    Message::Resize(width, height) => println!("調整大小：{width} x {height}"),
}
```

### 7. `Option` 表達有值或冇值，唔用 `null`
`Some(value)` 係有值，`None` 係冇值。處理所有情況用 `match`，只處理有值用 `if let Some(...)`，冇值時用預設值可以用 `unwrap_or(...)`；亂用 `unwrap()` 遇到 `None` 會 panic。

```rust
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 { None } else { Some(a / b) }
}

match divide(10.0, 2.0) {
    Some(result) => println!("10 / 2 = {result}"),
    None => println!("唔可以除以零"),
}

let fallback = divide(10.0, 0.0).unwrap_or(0.0);
```

### 8. `Vec` 係可變長度清單，`get` 比直接 index 安全
`push` 喺尾加元素，`pop` 移除最後一個並回傳 `Option`。`scores[0]` 超出範圍會 panic，`scores.get(10)` 就回傳 `None`。迴圈用 `for score in &scores` 借用元素，之後個 `Vec` 仲可以用。

```rust
let mut scores = vec![80, 90, 100];
scores.push(70);       // [80, 90, 100, 70]
let last = scores.pop(); // Some(70)，scores 變返 [80, 90, 100]

match scores.get(10) {
    Some(score) => println!("{score}"),
    None => println!("冇呢個分數"),
}
```

### 9. `HashMap` 用 key 搵 value，`insert` 固定兩個參數
`insert(key, value)` 固定入兩個參數；key 已存在會覆蓋舊 value 並回傳 `Some(舊值)`，新 key 就回傳 `None`。`get(key)` 回傳 `Option`，`entry(key).or_insert(value)` 只喺 key 唔存在時先加入。`HashMap` 冇固定次序。

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();
scores.insert(String::from("數學"), 90);
scores.insert(String::from("數學"), 95); // 覆蓋，數學變 95
scores.entry(String::from("科學")).or_insert(85);

match scores.get("數學") {
    Some(score) => println!("數學分數：{score}"),
    None => println!("冇數學分數"),
}
```

### 10. `Result` 處理可預期錯誤，取代大部份 exception
`Ok(value)` 係成功，`Err(error)` 係失敗連原因。`?` 會攞出 `Ok` 入面嘅值；遇到 `Err` 就即刻將錯誤回傳畀呼叫者。程式 bug、唔應該發生嘅情況先 panic。

```rust
fn parse_score(text: &str) -> Result<i32, String> {
    match text.parse::<i32>() {
        Ok(score) => Ok(score),
        Err(_) => Err(format!("「{text}」唔係有效分數")),
    }
}

fn double_score(text: &str) -> Result<i32, String> {
    let score = parse_score(text)?;
    Ok(score * 2)
}
```

## 之後點用呢份小抄

每次完成一課，我可以幫你加一節入嚟：新概念一句講晒、你運行成功嘅程式、你撞過嘅 error 同點解。咁你唔使再喺聊天記錄入面逐段搵返，休息完一開就知自己去到邊、下一步係咩。
