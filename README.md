# 表形式データの Chainer 学習実験

2015 年の実験です。`src/train.py` が CSV を読み、Chainer で小さいネットワークを学習します。入力にしている `input_data/for_program_bp_cre_basic_data.csv` はリポジトリに含まれていません（`.gitignore` 側でデータディレクトリを外しているため）。保守していません。

## 構成

- `src/train.py` 学習（`--gpu` で GPU ID、負なら CPU）
- `src/origin_train.py` `src/old_train.py` 以前の学習スクリプト
- `src/get_BP.py` `src/get_target.py` `src/get_target_ex.py` ターゲット抽出
- `src/align.py` `src/convert.py` 表の整形
- `src/graph.dot` ネットワーク図
- `src/test_sample.py` 確認用

```bash
python src/train.py --gpu -1
```

Chainer は現在メンテナンスされていません。
