# Cave World / 洞窟ワールド

## English

Cave World adds a cave focused world preset for Minecraft Java Edition 1.21.1 on NeoForge.

### Features

- Choose the **Cave World** preset when creating a new world.
- Customize settings from the world creation screen: night vision, fallen log and chest generation, monster spawning, and the starter kit.
- Chests contain at least six different item types and no more than 20 items total. Items are scattered across slots, with up to three items per slot.
- Coal, sticks, and torches each have a 30% loot roll; successful rolls add at least five, subject to the chest's 20-item limit.
- Fallen oak logs can generate in newly explored chunks.
- Optional infinite night vision, reapplied after death.
- Optional starter kit: one stone pickaxe, 128 torches, 16 bread, and 64 cobblestone.
- Respawning players are moved to a nearby safe cave when their respawn location is unsafe and a cave is available.
- Torches, lanterns, and other light-emitting block items illuminate the nearby area while held in either hand. This visual effect is client side.

### Requirements

- Minecraft Java Edition 1.21.1
- NeoForge 21.1.172 or later for Minecraft 1.21.1
- Java 21 to build from source

### Build

On Windows, run:

```powershell
.\gradlew.bat build
```

The mod jar is created in `build/libs/`.

## 日本語

Cave Worldは、Minecraft Java Edition 1.21.1／NeoForge向けの洞窟ワールドプリセットを追加します。

### 主な機能

- 新規ワールド作成時に**洞窟ワールド**を選択できます。
- ワールド作成画面から暗視、倒木・チェストの生成、モンスターのスポーン、スターターパックを設定できます。
- チェストには最低6種類のアイテムが入り、合計は最大20個です。アイテムはスロットに散らばり、1スロット最大3個です。
- 石炭・棒・松明はそれぞれ30%で抽選され、抽選時は最低5個入ります（チェスト全体の上限20個まで）。
- 新しく探索するチャンクにオークの倒木が生成されることがあります。
- 暗視を有効にすると無限時間の効果が付き、死亡後も再付与されます。
- スターターパックを有効にすると、石のツルハシ1本、松明128個、パン16個、丸石64個を受け取れます。
- 安全でない場所にリスポーンした場合、近くに安全な洞窟があれば移動します。
- 松明・ランタンなど光るブロックアイテムを左右どちらかの手に持つと、周囲を照らします。この効果はクライアント側で表示されます。

### 必要環境

- Minecraft Java Edition 1.21.1
- Minecraft 1.21.1対応 NeoForge 21.1.172以降
- ソースからビルドする場合はJava 21

### ビルド方法

Windowsでは次を実行します。

```powershell
.\gradlew.bat build
```

MODのjarは `build/libs/` に作成されます。
