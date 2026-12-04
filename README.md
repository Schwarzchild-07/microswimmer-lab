# 微生物流体シミュレーション実験（ホタテ貝定理・3点スイマー・パーセルスイマー）

石本健太『微生物流体力学』第3章・第4章に基づいた、**Google Colab でそのまま動かせる共同実験用ノートブック集**です。  
各ノートブックの **「Open in Colab」** バッジをクリックすると、2人それぞれが自分のブラウザ上（Google のサーバー上）で実行・パラメータ変更・グラフやアニメーションの確認を行えます。

## ノートブック一覧

| ファイル | 内容 | Google Colab |
| :--- | :--- | :--- |
| [01_three_sphere_swimmer.ipynb](./01_three_sphere_swimmer.ipynb) | **3点スイマー（Najafi–Golestanian モデル）**<br>・4段階ストローク（図3.11(a)）／サイン波の切り替え<br>・レイノルズ数 `Re` の調整（`Re=0` 理論式 (3.35) との比較・`Re>0` での破れ）<br>・周囲の流速場（流線）可視化・アニメーション | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Schwarzchild-07/microswimmer-lab/blob/main/01_three_sphere_swimmer.ipynb) |
| `02_purcell_and_scallop.ipynb` | **パーセルスイマー＆ホタテ貝モデル**（準備中）<br>・3リンクモデル（図3.10）と片関節固定ホタテ貝モデル | 準備中 |

## 使い方（共同作業のコツ）
1. 上の **Open in Colab** ボタンから開いて、上から順に `Shift + Enter` で実行してください。
2. 自分が実験して残したい変更は、Colab メニューの **「ファイル」→「ドライブにコピーを保存」** または GitHub へ保存してください。
3. 元のノートブックを更新したい場合は、GitHub 側のファイルを更新すれば、次に「Open in Colab」を開いたときに最新版が読み込まれます。
