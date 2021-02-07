必要であれば base image の opam, ocaml, ubuntu のバージョンを先に上げる。opam-slim 内の opam バージョンも上げる。

1. `satysfi.0.0.5-83-g360d941` のような名前でブランチを切る
1. ./Dockerfile, slim/Dockerfile, opam-slim/Dockerfile の SATySFi のバージョンを上げる
    - opam-slim は2箇所あるので注意すること
    - このとき satyrographos のバージョンも一緒に上げるので [default repo の satyrographos パッケージ](https://opam.ocaml.org/packages/satyrographos/)に新しいバージョンが出ていないかチェックする
1. README にあるイメージのバージョンを上げる
1. publish する
    - リリース名がそのままイメージのタグ名になる
    - `0.0.5-83-g360d941` のような名前にする
