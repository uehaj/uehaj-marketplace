# 検査用の関数の形

どれも、元のクレートを写した先に足す。`specs/` と `proofs/` も一緒に写す。調べたいのは `requires` から `ensures` が言えるか。本体は、具体例では対象の関数を実際に呼び、`wrong` では調べたい間違った答えを返す。`refused`、`excluded`、`det`、`same` は、返す値に関係しない式を調べるので、本体は飾りの定数でよい。

**通るはずの検査と、止まるはずの検査は、別のクレートに分ける。** 1つでも止まるとビルド全体が失敗し、通った証拠が残らない。

## 具体例（B）

```rattle
#[total]
fn ex1() -> u32
    ensures { result ≡ 500 }
{
    shipping(4999, 0, false)
}
```

## 間違った答えが約束を守るか（決着）

引数は残し、値は `requires` で決める。元の `ensures` は、`→` の付いた行も含めて、全部そのまま写す。元の `requires` も、忘れずに全部 `ensures` に写し、その値で呼べることも確かめる。

```rattle
#[total]
fn wrong(total: u32, people: u32) -> u32
    requires { total ≡ 10 }
    requires { people ≡ 3 }
    ensures value { result ≡ 3 }
    ensures callable { 0 < people }                                              // 元の requires
    ensures { total / people ≤ result × result ≤ total / people + 1 }            // 元の ensures
{
    3
}
```

通れば「この入力で 3 も約束を守る」。要求の答えが 4 なら、約束が弱いか読み違い。リストは `specs/` に `abbrev pub sample : List ℕ` として置く。

## 正しい答えを約束が拒むか（`refused`）

読み違いと弱い約束を分ける。通れば、約束は正しい答えを許していない（読み違いか、強すぎる約束）。例：要求では 5,000 円なら 0 円、元の約束が `a ≤ 5000 → result ≡ 500` のとき

```rattle
#[total]
fn refused(a: u32, r: u32) -> u8
    requires { a ≡ 5000 }
    requires { a ≤ 5000 → r ≡ 500 }    // 元の ensures の result を r に
    ensures { r ≢ 0 }                  // 0 が、要求の答え
{
    0
}
```

## 要求にある入力が、前提から外れるか（`excluded`）

元の `requires` に値を入れて、`→ ⊥`（成り立たない）を証明する。例：前提が `i < people` のとき

```rattle
#[total]
fn excluded() -> u8
    ensures { 3 < 3 → ⊥ }
{
    0
}
```

## 多くても1つか（C）

```rattle
#[total]
fn det(a: u32, r1: u32, r2: u32) -> u8
    requires { /* 元の requires */ }
    requires { /* 元の ensures の result を r1 に */ }
    requires { /* 元の ensures の result を r2 に */ }
    ensures { r1 ≡ r2 }
{
    0
}
```

- `det` は呼ばない。`r1` と `r2` は「約束を守る値なら何でも」という仮の値。
- 複数の答えを許す要求では、決まっているはずの部分だけを問う。例：`r1 ≡ length xs.now → r2 ≡ length xs.now`
- 誰も守れない約束でも通る。答えがあることは、具体例で別に見る。

## 突き合わせ（D）

```rattle
#[total]
fn same(a: u32, r: u32) -> u8
    requires { /* 共通の requires */ }
    requires { /* 約束1の result を r に */ }
    ensures { /* 約束2の result を r に */ }
{
    0
}
```

約束1と2を入れ替えたものも作る。止まった行が、足りない行か余分な行の候補。具体的な値で確かめるまでは決めない。先に「約束1から約束1」が通ることを見て、探索が弱いだけでないことを確かめる。

## 動かして比べる

`src/main.rt` の先頭を `#![dialect(Rust)]`、`BUILD.bazel` に `deps = ["//library/std"]` を足し、約束を外した写しで総当たりする。件数と不一致の数を `println!` で出す（`main` に `#[unconfined]` が要る）。
