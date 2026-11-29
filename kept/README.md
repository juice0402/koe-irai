# kept（とっておく曲）

お金をかけて作った曲のうち、いまは使わないけれど、あとで使うかもしれない曲を残す場所（11/21 しょーくん「BもCもめちゃくちゃいい曲だから何かに使うかもしれない。せっかくお金かけて作ったんだし、どこかに保存しておいて」）。

- 「声を作る」（make.mjs）はここをさわらない。依頼書を変えても消えない
- 使うときは自分のゲームの assets にコピーし、音の一覧（出どころ）に、下の表の「出どころ」をそのまま書く
- どの曲も AI（Google の Lyria）で作った曲。「人が演奏した」と書かない。クレジットの義務なし

## okashi/lyria-2026-11-21（まぜまぜおかし屋のためし・30秒）
出どころ：koe-irai・Lyria:lyria-3-clip-preview（2026-11-21・prompt は requests/_test/lyria-okashi-hiru.yml と lyria-okashi-yoru.yml）

| ファイル | 曲 | ループ版 |
| --- | --- | --- |
| hiru-a.mp3 | 昼のお店 A：オルゴール・ピチカート・フルート・ピアノ（ヘ長調・100BPM）→ この方向で2分の曲を作った | hiru-a_loop.mp3 |
| hiru-b.mp3 | 昼のお店 B：ウクレレ・アコースティックギター・鉄琴・手拍子（ハ長調・96BPM） | hiru-b_loop.mp3 |
| hiru-c.mp3 | 昼のお店 C：かるいジャズ・ピアノ・ビブラフォン・ブラシのドラム（変ロ長調・108BPM） | hiru-c_loop.mp3 |
| yoru-a.mp3 | 夜のバトル A：四角い音のリード・ブラス・ストリングス（イ短調・150BPM）→ ほのかの2分の曲 | yoru-a_loop.mp3 |
| yoru-b.mp3 | 夜のバトル B：かわいいオーケストラ（ニ短調・140BPM）→ わかばの2分の曲 | yoru-b_loop.mp3 |
| yoru-c.mp3 | 夜のバトル C：エレクトロポップ（ホ短調・145BPM）→ みなもの2分の曲 | yoru-c_loop.mp3 |

2分の曲（lyria-3.5・8本）は out/_test/lyria-okashi-full/ にある（requests/_test/lyria-okashi-full.yml を変えると作りなおされて消えるので、変える前にここへコピーする）。

## okashi/lyria-2026-11-23（まぜまぜおかし屋の夜市・2分）
出どころ：koe-irai・Lyria:lyria-3.5（2026-11-23・prompt は requests/okashi/bgm-ichi.yml）。しょーくんは A（ichi.mp3）をえらんで夜市に入れた。B も「どこかで使うかもしれない」（11/23）

| ファイル | 曲 | ループ版 |
| --- | --- | --- |
| ichi_2.mp3 | 夜市 B：ランタンの夜市・アコーディオン・マンドリン・ゆったり3拍子（ニ短調・96BPM）・ループ 67.2秒 | ichi_2_loop.mp3 |

## sumo/lyria-2026-11-30（紙一重のためし・30秒）
出どころ：koe-irai・Lyria:lyria-3-clip-preview（2026-11-30・prompt は requests/sumo/heya.yml・mae.yml・tori.yml・kiri.yml・fuku.yml）。5つの場面×3方向のためし15本を全部残す（しょーくん「サンプルで作った曲もせっかくお金使ったから、どこかで使うかもしれないし念のためストックしておいてね」）

| ファイル | 曲 | ループ版 |
| --- | --- | --- |
| heya-a.mp3 | ① 部屋 A：三味線と鼓でのどか・朝の木の稽古場（ニ短調の五音・84BPM）・ループ 22.9秒 | heya-a_loop.mp3 |
| heya-b.mp3 | ① 部屋 B：琴と篠笛でやわらか（ト長調の五音・90BPM）・ループ 21.3秒 | heya-b_loop.mp3 |
| heya-c.mp3 | ① 部屋 C：和楽器＋やさしいビート・三味線と琴に lo-fi のビート（イ短調の五音・80BPM）→ えらんだ。この方向で2分の曲（heya-full）・ループ 18.0秒 | heya-c_loop.mp3 |
| mae-a.mp3 | ① 勝負を選んでから A：和太鼓がじわじわ迫る・尺八の長い音（ホ短調・100BPM）・ループ 14.4秒 | mae-a_loop.mp3 |
| mae-b.mp3 | ① 勝負を選んでから B：三味線の速いリフと太鼓（イ短調・120BPM）→ えらんだ。この方向で2分の曲（mae-full）・ループ 16.0秒 | mae-b_loop.mp3 |
| mae-c.mp3 | ① 勝負を選んでから C：拍子木と低い太鼓の静かな緊張（ニ短調・90BPM）・ループ 21.3秒 | mae-c_loop.mp3 |
| tori-a.mp3 | ② 取組 A：和太鼓の迫力・大太鼓と締太鼓・篠笛（ニ短調・140BPM）・ループ 16.3秒 | tori-a_loop.mp3 |
| tori-b.mp3 | ② 取組 B：津軽三味線の速いバトル（ホ短調・150BPM）・ループ 14.4秒 | tori-b_loop.mp3 |
| tori-c.mp3 | ② 取組 C：和楽器×ロック・エレキギターと太鼓・三味線の旋律（イ短調・145BPM）→ えらんだ。ゲームの12曲の1つ・ループ 23.2秒 | tori-c_loop.mp3 |
| kiri-a.mp3 | ③ 力士・切る A：琴と尺八の二重奏・春のおだやかな海（ニの都節・72BPM）→ えらんだ。この方向で2分の曲（kiri-full）・ループ 19.9秒 | kiri-a_loop.mp3 |
| kiri-b.mp3 | ③ 力士・切る B：琴ひとつで澄んだ音（ト短調の五音・76BPM）・ループ 13.8秒 | kiri-b_loop.mp3 |
| kiri-c.mp3 | ③ 力士・切る C：琴・笙・龍笛の雅楽寄り（64BPM）・ループ 14.8秒 | kiri-c_loop.mp3 |
| fuku-a.mp3 | ④ 福箱 A：きらきら・琴のグリッサンドと鈴（ハ長調の五音・110BPM）・ループ 13.9秒 | fuku-a_loop.mp3 |
| fuku-b.mp3 | ④ 福箱 B：お祭り・篠笛と鉦と太鼓（ト長調の五音・125BPM）→ えらんだ。ゲームの3曲の1つ・ループ 15.4秒 | fuku-b_loop.mp3 |
| fuku-c.mp3 | ④ 福箱 C：ドキドキ・締太鼓の連打（ニ短調・130BPM）・ループ 14.8秒 | fuku-c_loop.mp3 |
