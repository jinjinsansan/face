# 🎭 FaceFusion Studio

Google Colab で [FaceFusion](https://github.com/facefusion/facefusion) を使うためのノートブック集。

GPUなしのPCでも、Googleのクラウド GPU を使って顔交換・高画質化・リップシンクなどが可能です。

---

## 🚀 クイックスタート

### 1. 下のボタンをクリック

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jinjinsansan/facefusion-studio/blob/main/FaceFusion_Studio.ipynb)

### 2. GPU を設定

メニュー「ランタイム」→「ランタイムのタイプを変更」→ **T4 GPU** を選択

### 3. セルを上から順に ▶ で実行

最後のセルで Web UI の URL が表示されるので、クリックして操作開始！

---

## 🎯 できること

| 機能 | 説明 |
|------|------|
| 🔄 Face Swap | 写真・動画の顔を別の顔に差し替え |
| ✨ Face Enhancer | 低解像度の顔をAIで高画質化 |
| 🎤 Lip Sync | 音声に合わせて口の動きを合成 |
| 🧹 Background Remover | 背景を除去（透過PNG出力） |
| 👶👴 Age Modifier | 顔の年齢を変更 |
| 😀 Expression Restorer | 顔交換後の表情を自然に復元 |

---

## 📁 ファイル構成

```
facefusion-studio/
├── FaceFusion_Studio.ipynb   # メインノートブック（Colab用）
└── README.md                 # このファイル
```

---

## 💰 Colab 料金

| プラン | 月額 | GPU | セッション時間 |
|--------|------|-----|-------------|
| 無料 | ¥0 | T4 | 約4時間/回 |
| Pro | 約¥1,200 | T4/V100 | 約12時間/回 |
| Pro+ | 約¥5,900 | A100対応 | 約24時間/回 |

---

## 📝 注意事項

- FaceFusion のライセンスは **OpenRAIL-AS** です（悪用禁止）
- ディープフェイクの悪用（なりすまし・詐欺）は法律で禁じられています
- 他人の顔を無断で使用しないでください
- Colab の無料枠には使用制限があります（GPU使いすぎると一時的に制限）

---

## 🔗 参考リンク

- [FaceFusion 公式](https://facefusion.io/)
- [FaceFusion ドキュメント](https://docs.facefusion.io/)
- [FaceFusion GitHub](https://github.com/facefusion/facefusion)
- [Google Colab](https://colab.research.google.com/)
