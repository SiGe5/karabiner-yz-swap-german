# Swap Y and Z only for German input (Karabiner-Elements, macOS)

On a German keyboard, Y and Z are swapped compared with Japanese/English keyboards. This macOS Karabiner-Elements rule swaps Y and Z only while the input language is German, so Japanese/English input stays unchanged on the same physical keyboard.

## How to use
1. Open Karabiner-Elements.
2. Go to Complex Modifications.
3. Click "Add your own rule".
4. Paste the rule object (the content of `rules[0]` in `yz-swap-german.json`: the `description` and `manipulators` part).

Alternatively, place `yz-swap-german.json` in `~/.config/karabiner/assets/complex_modifications/` and enable it in Complex Modifications.

---

# ドイツ語入力のときだけYとZを入れ替え (Karabiner-Elements、Mac用)

ドイツ語キーボードは、日本語や英語のキーボードとYとZの位置が逆です。このルールは、入力言語がドイツ語のときだけYとZを入れ替えます。同じ物理キーボードで、日本語入力のときはそのままです。

## 使い方
1. Karabiner-Elementsを開く
2. Complex Modificationsタブを開く
3. 「Add your own rule」を押す
4. `yz-swap-german.json` の `rules[0]` の中身 (descriptionとmanipulatorsの部分) を貼り付ける

または、`yz-swap-german.json` を `~/.config/karabiner/assets/complex_modifications/` に置いて、Complex Modificationsで有効にしてください。
