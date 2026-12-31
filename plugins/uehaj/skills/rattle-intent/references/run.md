# 動かし方

Rattle（https://github.com/anthropics/rattle ）は x86-64 Linux 専用で、Bazel でビルドする。環境の作り方は公式の README に従う。確かめたのは、コミット `3237c149`（2026年12月）。書き方は変わることがある。

ほかの OS では、x86-64 Linux のプログラムが動く仮想マシンの中で動かす（Apple シリコンの Mac では、Lima と Rosetta で動いた）。ホストのファイルは読むだけにし、写しを仮想マシンの中に作る。

```sh
# Rattle のリポジトリの rattle/ で
mkdir -p playground/NAME && cp -R /path/to/NAME/. playground/NAME/   # NAME の中に NAME ができるのを防ぐ
bazel build //playground/NAME          # 判定。終了コード 0 で証明成功
# bazel run //playground/NAME.dev      # 直している間。ゴールと貼る文が出る。判定ではない
```

- フォルダー名、`BUILD.bazel` の `name`、`proofs/` の中の `Rattle.NAME` を揃える。
- リポジトリの中では `load("//bazel:rules.bzl", "rattle_binary")`、`deps = ["//library/std"]` と書く（`@rattle` は付けない）。
- スクリプトにするときは、`bazel build` を最後の行に置く。後ろに `echo` やパイプを置くと、失敗しても終了コードが 0 になる。
- ビルドに失敗しても、前の実行ファイルが `bazel-bin/` に残る。成否は終了コードで見る。
- ビルド中にファイルを保存しない。
