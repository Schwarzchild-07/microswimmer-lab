# 微生物流体シミュレーション実験（ホタテ貝定理・3点スイマー・パーセルスイマー）

石本健太『微生物流体力学』第3章・第4章に基づいた、**Google Colab でそのまま動かせる共同実験用ノートブック集**です。  
各ノートブックの **「Open in Colab」** バッジをクリックすると、2人それぞれが自分のブラウザ上（Google のサーバー上）で実行・パラメータ変更・グラフやアニメーションの確認を行えます。

## ノートブック一覧

| ファイル | 内容 | Google Colab |
| :--- | :--- | :--- |
| [01_three_sphere_swimmer.ipynb](./01_three_sphere_swimmer.ipynb) | **3点スイマー（Najafi–Golestanian モデル）× 2次元 Navier–Stokes 流体**<br>・任意のレイノルズ数 `Re` の2次元非圧縮流体中で実際に泳ぐ連成シミュレーション<br>・4段階ストローク（図3.11(a)）／サイン波の切り替え ＆ スライダー操作<br>・複数 `Re` の一括比較（ストークス近似の破れ・片腕往復運動＝ホタテ貝モードの検証）<br>・周囲の渦度・流速ベクトル場の可視化とアニメーション | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Schwarzchild-07/microswimmer-lab/blob/main/01_three_sphere_swimmer.ipynb) |
| `02_purcell_and_scallop.ipynb` | **パーセルスイマー＆ホタテ貝モデル**（準備中）<br>・3リンクモデル（図3.10）と片関節固定ホタテ貝モデル | 準備中 |

## 自動保存を有効にする使い方（共同作業のコツ）

Google Colab で GitHub の URL（上の Open in Colab リンク）を直接開いた状態は「閲覧用のプレビュー」であり、**Colab には GitHub へ自動で直接保存する機能がありません**（そのため上部に「変更内容を保持するにはGitHubに保存してください」と表示されます）。

変更が消えないように自動保存を効かせるには、次の方法を使ってください：

1. **Google ドライブから開く（最初から自動保存が効きます）**  
   - ご自身の Google ドライブ内の `マイドライブ > Colab Notebooks > microswimmer-lab` に同期されたノートブックを開くと、数秒おきに自動で保存されます。
2. **ペアの人が Open in Colab から開いた場合（初回に1回だけ保存操作）**  
   - Open in Colab で開いた直後に、メニューの **「ファイル」→「ドライブにコピーを保存」** を1回クリックしてください。以後はその人専用の Google ドライブ上で自動保存が有効になります。
3. **GitHub 側の共有版を更新したいとき**  
   - 実験の区切りで共有用テンプレートも更新したい場合は、Colab の **「ファイル」→「GitHub にコピーを保存」**（またはローカルからの `git push`）で反映できます。
