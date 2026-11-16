# kanji-complété

漢字やかなのファイル名を、かなやローマ字の「読み」で補完する zsh プラグインです。ひらがなとカタカナも区別せずに補完します。

## インストール

```zsh
git clone https://github.com/kamataryo/kanji-complete ~/.kanji-complété
```

`~/.zshrc` に追記します。

```zsh
autoload -Uz compinit && compinit
source ~/.kanji-complété/kanji-complété.plugin.zsh
```

読みで補完するには mecab（または kakasi）が必要です。

```zsh
brew install mecab mecab-ipadic
```

## 補完例

```
ls てす<TAB>     →  ls テスト.txt
ls 東京た<TAB>   →  ls 東京タワー.txt
ls ぎじ<TAB>     →  ls 議事録.md
ls gijir<TAB>    →  ls 議事録.md
ls tuku<TAB>     →  ls 机.txt
```

mecab の読みで当たらない名前は、漢字を 1 字ずつ音読みにした読みでも探します（`rits-syu<TAB>` → `rits-出講`）。音読みの表 `onyomi.txt` は [Unihan Database](https://www.unicode.org/reports/tr38/) の kJapaneseOn から作ったものです（Unicode License v3）。

ローマ字読みが不要なら `zstyle ':completion:*' yomi-romaji no` を追記してください。
