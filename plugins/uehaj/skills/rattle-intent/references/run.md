# 動かし方

Rattle（https://github.com/anthropics/rattle ）は x86-64 Linux 専用で、Bazel でビルドする。環境の作り方は公式の README に従う。確かめたのは、コミット `3237c149`（2026年12月）。書き方は変わることがある。

ほかの OS では、x86-64 Linux のプログラムが動く仮想マシンの中で動かす（Apple シリコンの Mac では、Lima と Rosetta で動いた）。ホストのファイルは読むだけにし、写しを仮想マシンの中に作る。

```sh
# check.sh（初回だけ。写し先がもうあれば、上書きせずに止まる）
set -eu
cd /path/to/rattle-repo/rattle         # Rattle のリポジトリの rattle/
mkdir playground/NAME
cp -R /path/to/NAME/. playground/NAME/
rc=0
bazel build //playground/NAME > ~/NAME.log 2>&1 || rc=$?
grep -E '^error|^ *goal|-- at' ~/NAME.log || true
exit $rc                               # 判定は、この終了コード
```

写した先を直した後は、写し直さずに、`mkdir` と `cp` の行を除いたものを動かす。元から写してやり直すときは、`NAME_2` のような新しい名前で写す。`BUILD.bazel` の `name` と、`proofs/` の中の `Rattle.NAME` も `NAME_2` に直す。`mkdir -p` に変えて重ねて写すと、直した所や、消したはずのファイルが混ざる。

- 終了コード 0 が証明の成功を意味するのは、証明が有効なときだけ。先に、調べる関数がビルド対象に入っていることと、`BUILD.bazel` の `proved = False`、コードの `unproved`、足した公理（`axioms`）がないことを見る。
- フォルダー名、`BUILD.bazel` の `name`、`proofs/` の中の `Rattle.NAME` を揃える。
- リポジトリの中では `load("//bazel:rules.bzl", "rattle_binary")`、`deps = ["//library/std"]` と書く（`@rattle` は付けない）。
- `set -e` を外さない。外すと、`mkdir` が止まっても `cp` が動き、上書きする。`bazel build` をパイプにつながない。パイプは、`set -e` があっても失敗を隠す。
- 直している間は `bazel run //playground/NAME:NAME.dev` で、ゴールと貼る文を見られる。判定ではない。
- 失敗したのに絞った行が出ないときは、`~/NAME.log` の全文を見る。`-- at` の行に、反例の値が出ることがある。
- ビルドに失敗しても、前の実行ファイルが `bazel-bin/` に残る。成否は終了コードで見る。
- ビルド中にファイルを保存しない。
