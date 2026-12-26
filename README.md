# Choco Ball Dual

左右分割・デュアルトラックボールキーボード「Choco Ball Dual」の ZMK ファームウェアです。

## 書き込みファイルの入手

1. このリポジトリを Fork し、「Actions」タブでワークフローを有効にします。
2. `config/Choco_Ball_Dual.keymap` を編集すると、自動でビルドが始まります。
3. 「Actions」タブで完了したビルドを開き、下の「Artifacts」から `firmware` をダウンロードします。

| ファイル名 | 書き込み先 |
|---|---|
| `Choco_Ball_Dual_left ...uf2` | 左手側の XIAO |
| `Choco_Ball_Dual_right ...uf2` | 右手側の XIAO |
| `settings_reset ...uf2` | ペアリングをやり直すとき(左右両方) |

## キーマップ

![キーマップ](docs/keymap.png)

- パソコン側のキーボード配列は **英語配列(US)** の前提です。日本語配列(JIS)の設定だと、記号が図と違う文字になります。
- 右トラックボールを動かすと MOUSE レイヤーに入り、止めて1秒で戻ります。時間は `Choco_Ball_Dual_left.overlay` の `zip_temp_layer 1 1000`(ミリ秒)で変えられます。
- ZMK Studio でキーマップを変えたことがある場合は、その内容が優先されます。新しいキーマップにするには、先に `settings_reset` を書き込んでください。

## 左トラックボール(スクロール)の調整

`config/boards/shields/Choco_Ball_Dual/Choco_Ball_Dual_left.overlay` の `zip_x_scaler` と `zip_y_scaler` の `1 90` を変更します。
数字を小さくすると速く(例: `1 60`)、大きくすると遅く(例: `1 120`)なります。

## クレジット

キー配列と設定の一部は [KobitoKey_QWERTY](https://github.com/juichi50iii/KobitoKey_QWERTY)(juichi50iii 氏)を元にしています。

キーマップの考え方は [moNa2](https://github.com/sayu-hub/zmk-config-moNa2) と [roBa](https://github.com/kumamuk-git/zmk-config-roBa) を参考にしています。
