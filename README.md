# NFSHP2 Track Slots Mod

**Up to 32 tracks in Track Select** in *Need for Speed: Hot Pursuit 2* (PC). The original game shows 12. Your added tracks come after them, and the original tracks stay in place.

> **v1.0.0.0:** large tracks. A track can now ask for more memory than the original game sets aside. See [Large tracks](#large-tracks).

> [!IMPORTANT]
> **This mod contains no tracks.** It shows tracks that you have added yourself. See [Add a track](#add-a-track).

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `trackslots.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (included) | PCs that need DXVK to run the game. Needs Vulkan 1.3 |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who already use ASI mods |

Already using the [Weather](https://github.com/m002017jp/NFSHP2-Weather-Mod) or [Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) mod? Take the package with the same name. Weather 0.9.6.1 and Car Slots 1.0.1.0 have the same mod host as this version, so the order does not matter. With older versions of them, or with PS2 Physics 0.9.9.0 or PS2 AI 0.9.9.0, copy this package last, so that the newer mod host stays.

---

## English

### What it does

The game reads up to 32 tracks from `Tracks\Tracks.ini`, but Track Select shows only the first 12. This mod adds the rest, `[track12]` to `[track31]`.

- **Ready to race:** every added track is unlocked, and the game remembers it as your last choice.
- **Own name, photo, and 3-D route** for each track in Track Select.
- **Own records:** laps, top speed, average speed, and the best time per car, listed on the statistics screen.
- **Large tracks:** a track can ask for more memory than the original game sets aside. See [Large tracks](#large-tracks).
- **Incomplete tracks are hidden:** a track with a missing folder, or with missing, empty, or cut-off files, is left out of the list.
- **Your saved game keeps its original format.** The choice and the records of added tracks are stored in `Mod\trackslots\profiles\`.
- Nothing outside the `Mod` folder is changed.

Multiplayer, the main-menu Quick Race button, and the career events use only the 12 original places.

### Requirements

- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY**. On any other version the mod stays off.
- Windows 10 / 11
- At least one added track

### Install

1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** if there is a `d3d8.dll` from another wrapper (dgVoodoo, DXVK), rename it to `d3d8.dll.bak`. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Standard or DXVK package of this mod, Weather, or Car Slots). Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game: Quick Race → Single Challenge → Track Select. The added tracks come after the 12 original ones.

Updating from 0.9.9.9: replace all files with the new ones, but keep the folder `Mod\trackslots\profiles`. It holds your records.

`readme.txt` in each zip has the full guide, including how to uninstall.

### Add a track

**With a tool:** [NFSHP2 PU Track Converter](https://github.com/m002017jp/NFSHP2-PU-Track-Converter) 0.9.9.2 or later adds the tracks of your own copy of *Need for Speed: Porsche Unleashed*. It does the steps below for you.

**By hand**, for a complete Hot Pursuit 2 track folder:

1. Make a backup copy of `Tracks\Tracks.ini`.
2. Put the track folder into `Tracks\`. Its name must have 11 characters or fewer.
3. Add a section to `Tracks\Tracks.ini` with the next free number. The first one is `[track12]`, because the game counts from 0:

```ini
[track12]
name=MyTrack
displayName=MyTrack
id=12
loop=1
trackDescrip=kTxtBeginner
m_price[0]=0
m_price[1]=0
m_price[2]=0
m_price[3]=0
length=5.0
```

| Key | Meaning |
|---|---|
| `name` | the track folder |
| `id` | the same number as the section |
| `loop` | 1 = laps, 0 = one way |
| `trackDescrip` | `kTxtBeginner`, `kTxtIntermediate`, or `kTxtAdvanced` |
| `length` | length in km |

- **Do not skip a number:** the game stops reading at the first gap.
- The number also chooses the route: the remainder of the number divided by 3 gives `level00`, `level01`, or `level02` (backward: `level03`, `level04`, or `level05`).

Optional files in the track folder: `TrackPhoto.bmp` (256 × 256 pixels, 24-bit) for the photo, and `TrackInfo.ini` (UTF-8) for the name:

```ini
[Track]
Version = 1
Name = My Track
```

### Large tracks

Some tracks need more memory than the original game sets aside. Such a track says so in its `TrackInfo.ini`, and this mod gives the game that memory when it starts:

```ini
[Track]
Version = 1

[Memory]
TrackHeapMB = 122
CompartmentBufferKB = 2048
```

| Key | Meaning | Original game |
|---|---|---|
| `TrackHeapMB` | memory for the whole track, in MB | 43 |
| `CompartmentBufferKB` | room for the track's largest `compNN.viv` file, in KB | 300 |

- NFSHP2 PU Track Converter writes these lines for the tracks that need them. You can also write them yourself.
- As long as no such track is installed, the game's memory stays as it was.
- With one installed, the game uses more memory in every race. Start it with an exe that can use 4 GB: [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) makes one, `nfshp2_laa.exe`.
- If the game does not get the memory, the track is left out of the list.

### Settings — `Mod\trackslots\NFSHP2-trackslots.ini`

Every setting is explained in English, Japanese, and Chinese. The file is read when the game starts.

| Setting | Default | |
|---|---|---|
| `Menu` | 1 | 0 = Track Select shows 12 tracks |
| `TrackCheck` | 1 | 0 = also list incomplete tracks. They can crash the game |
| `LargeTracks` | 1 | 0 = no extra memory; large tracks are left out of the list |
| `Records` | 1 | 0 = no records for added tracks |
| `Photos` | 1 | 0 = added tracks show an original track's photo |
| `Routes` | 1 | 0 = no 3-D route for added tracks |

Leave the settings with `Guard` in their name on: they protect your saved game.

### Known issues

- A track is missing from the list: check `Tracks.ini` for a gap in the numbers. To see why a track was hidden, set `Log=1` in `Mod\NFSHP2-host.ini`, start the game once, and look for `is not listed` in the log.
- The check does not read everything inside the files. A track with damaged contents can still be listed.
- Records belong to the number and the folder of a track. If you move a track to another number, its old records are not shown.
- The list shows letters of Western European languages. Other letters lose their accent, or the folder name is shown instead.
- If records or 3-D routes are not kept, Windows may be blocking the game from writing to `Mod\trackslots\` (for example under Program Files).

### Bug reports

While you play, no log is written to your disk: it stays in memory and is saved only when the game crashes with an error window. In the DXVK package, DXVK's own log is off as well. For any other problem, set `Log=1` in `Mod\NFSHP2-host.ini` and play until it happens again. Then open an [Issue](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod/issues) and attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`). The log can contain folder names of your PC, so look through it before you post it.

---

## 日本語

*Need for Speed: Hot Pursuit 2*（PC 版）の **Track Select に最大 32 コース**を表示します（元のゲームは 12）。追加したコースは後ろに並び、元のコースはそのままです。**コースは同梱していません。**

- 追加したコースはすべて解放済みで、最後に選んだコースも記憶します。
- コースごとに名前、写真、3D ルート、記録（周回数、最高速度、平均速度、車ごとのベストタイム）があります。
- フォルダーがない、またはファイルが足りないコースは一覧に出しません。
- セーブデータの形式は変わりません。追加したコースの選択と記録は `Mod\trackslots\profiles\` に保存します。
- `Mod` フォルダーの外のファイルは変更しません。
- マルチプレイ、メインメニューの Quick Race ボタン、キャリアのイベントは元の 12 か所だけを使います。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**、Windows 10 / 11、追加したコース 1 つ以上。

**パッケージ：** 標準版（Standard）はほとんどの方向け、DXVK 版は Vulkan 1.3 が必要、ASI 版は Ultimate ASI Loader 用です。**1 つだけ**選び、混ぜないでください。Weather MOD や Car Slots MOD を使っている場合は、同じ名前のパッケージを選んでください。Weather 0.9.6.1 と Car Slots 1.0.1.0 は MOD ホストが同じなので、順番は関係ありません。それより古いバージョンや、PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0 と使う場合は、このパッケージを最後にコピーしてください。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピーします。Quick Race → Single Challenge → Track Select で確認できます。0.9.9.9 からの更新では、すべてのファイルを置き換え、記録が入っている `Mod\trackslots\profiles` フォルダーは残してください。詳細は zip 内の `readme.txt` にあります。

**コースの追加：** [NFSHP2 PU Track Converter](https://github.com/m002017jp/NFSHP2-PU-Track-Converter) 0.9.9.2 以降で、お持ちの *Porsche Unleashed* のコースを追加できます。手動の場合は、コースフォルダー（名前は 11 文字以内）を `Tracks\` に置き、`Tracks\Tracks.ini` に `[track12]` から順番にセクションを追加します（[書き方の例](#add-a-track)）。番号を飛ばすと、その後ろのコースは読み込まれません。

**大きなコース：** 元のゲームが用意するメモリーでは足りないコースは、`TrackInfo.ini` の `[Memory]` に必要な量を書いておくと、この MOD がゲーム起動時に用意します（[書き方の例](#large-tracks)）。必要なコースには NFSHP2 PU Track Converter が自動で書き込みます。そのようなコースがなければ何も変わりません。あるときはどのレースでもメモリー使用量が増えるので、[NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) で作った `nfshp2_laa.exe` で起動してください。メモリーを確保できなかったコースは一覧に出ません。

**既知の問題：** 中身が壊れたコースは一覧に出ることがあります／コースの番号を変えると、前の記録は表示されません／日本語の名前は一覧に出せず、フォルダー名になります。

**不具合の報告：** プレイ中、ログはディスクに書き込みません（DXVK 版の DXVK 自身のログも含む）。ログはエラーのウィンドウが出て落ちたときだけ保存されます。それ以外の場合は `Mod\NFSHP2-host.ini` を `Log=1` にし、もう一度起きるまで遊んでから、`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を [Issue](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod/issues) に添付してください。ログには PC のフォルダー名が含まれることがあるので、公開する前に中身を確認してください。

---

## 繁體中文

讓 *Need for Speed: Hot Pursuit 2*（PC 版）的 **Track Select 最多顯示 32 條賽道**（原版 12 條）。加入的賽道排在後面，原有賽道維持不變。**本 mod 不含任何賽道。**

- 加入的賽道一律已解鎖，也會記住你上次選的賽道。
- 每條賽道有自己的名稱、照片、3D 路線圖和紀錄（圈數、最高速、平均速度、每台車的最佳時間）。
- 資料夾不存在或檔案不完整的賽道不會出現在清單。
- 存檔格式不變。加入的賽道的選擇和紀錄存在 `Mod\trackslots\profiles\`。
- 不修改 `Mod` 資料夾以外的檔案。
- 多人連線、主選單的 Quick Race 按鈕和生涯賽事只使用原有的 12 個位置。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**、Windows 10 / 11、至少一條加入的賽道。

**套件：** 標準版（Standard）適合大多數玩家，DXVK 版需要 Vulkan 1.3，ASI 版給 Ultimate ASI Loader 使用。**只選一種**，不要混用。已經在用 Weather mod 或 Car Slots mod 的話，請選同名套件。Weather 0.9.6.1 和 Car Slots 1.0.1.0 的 mod host 相同，順序沒有關係；更舊的版本，或 PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0，請先複製它們，最後才複製本套件。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。到 Quick Race → Single Challenge → Track Select 確認。從 0.9.9.9 更新時請取代全部檔案，但保留 `Mod\trackslots\profiles` 資料夾，裡面是你的紀錄。詳細說明見 zip 內的 `readme.txt`。

**加入賽道：** [NFSHP2 PU Track Converter](https://github.com/m002017jp/NFSHP2-PU-Track-Converter) 0.9.9.2 或更新的版本，可以加入你自己的 *Porsche Unleashed* 裡的賽道。手動的話，把賽道資料夾（名稱最多 11 個字元）放進 `Tracks\`，再到 `Tracks\Tracks.ini` 從 `[track12]` 開始依序加入段落（[寫法範例](#add-a-track)）。編號跳號的話，後面的賽道不會被讀取。

**大型賽道：** 有些賽道需要的記憶體超過原版遊戲準備的量。只要賽道的 `TrackInfo.ini` 在 `[Memory]` 寫明需要多少，本 mod 就會在遊戲啟動時準備好（[寫法範例](#large-tracks)）。NFSHP2 PU Track Converter 會替需要的賽道自動寫好。沒有裝這種賽道時一切不變；有裝時每場比賽都會多用一些記憶體，請用 [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) 做出的 `nfshp2_laa.exe` 啟動遊戲。拿不到記憶體的賽道不會出現在清單。

**已知問題：** 內容損壞的賽道仍可能出現在清單／賽道編號改變後，舊紀錄不會顯示／清單無法顯示中文名稱，會改用資料夾名稱。

**回報問題：** 遊玩時不會把 log 寫進硬碟（DXVK 版的 DXVK 自己的 log 也一樣）。只有遊戲跳出錯誤視窗當掉時才會存下 log。其他問題請先把 `Mod\NFSHP2-host.ini` 的 `Log` 設成 1，玩到問題再次出現，再到 [Issue](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod/issues) 附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`）。log 可能含有你電腦的資料夾名稱，公開之前請先看過內容。

---

Fan-made mod by Mori. Freeware; the source code is not published. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
