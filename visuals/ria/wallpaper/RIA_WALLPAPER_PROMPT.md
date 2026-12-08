# RIA_WALLPAPER_PROMPT — v1.0

- 作成日: 2026-12-08 JST
- 状態: HISTORICAL / PROVISIONAL（v1.0方針の第1回探索試験3枚実施済み。移行基準未達。有料生成未実施）
- 試験結果・作者評価・v1.1差分候補: [RIA_WALLPAPER_TEST_LOG.md](RIA_WALLPAPER_TEST_LOG.md)。光・机越しの構図は更新後の仕様正本を優先する。以下のv1.0プロンプト本文は比較用に保存し、改変しない。
- Authority: [RIA_WALLPAPER_SPEC.md](RIA_WALLPAPER_SPEC.md) のFIXED項目を優先。本書はその実行用派生であり、凛愛の固有設定や正本を変更しない。
- 最終出力: 1320 × 2868 px（幅×高さ、110:239）。Apple公式仕様確認済み。生成時のサイズは使用モデルの対応範囲に合わせる。
- SFW厳守。一人一枚、一構図。別キャラクターを参照しない。
- 生成・課金は作者の明示指示を待つ。

## 1. 参照と暫定条件

採用済み凛愛のフェイスアップと正面全身を優先して参照する。斜め45度マスタはポーズ変更時の同一性確認に使用可能。マスタの衣装・白背景・通常時表情を今回の画像へ転写しない。採用済み画像のGitパスは未確認。参照画像を入力できない場合はテキスト単独試験と明記し、参照あり試験と混同しない。別人から補完しない。

身長151cm、176cm男性のPOVは現行採用候補。数値化したレンズ焦点距離、手の座標、光量は未指定。髪飾りは既存MDの暫定解釈（本人左側に黒リボン＋シルバーのハート、ピンクなし）で試験案を記載するが、正式生成前に作者確認可能。マイク本体は白を暫定採用。靴は画角外なので実行プロンプトに入れない。その他の未確定装飾や機材は必須にしない。

## 2. 統合ポジティブプロンプト（英語）

自然言語型モデルでは以下を一続きの指示として使用する。タグ型モデルへの変換や重み付けは対象モデル決定後に行う。参照画像がある場合にのみ参照指定を適用する。

```text
Create one immersive, full-bleed, ultra-tall portrait smartphone wallpaper featuring only Ria, an independent fictional 21-year-old adult woman. Preserve the approved Ria facial identity, body proportions, hair and established anime rendering from her own reference images when supplied. Do not copy the reference outfit, background or neutral expression.

Scene and composition: a viewer's first-person perspective from the monitor side, as if the entire smartphone display were a transparent window into Ria's room. Slightly downward viewing angle from a taller viewer (176 cm), with Ria (151 cm) looking up. Frame her from head to upper thighs, slightly right of center, with no artificial blank space, clock area, borders or device frame. The entire image is a continuous scene. Keep her face and both eyes clearly visible.

Capture the precise moment she leans forward toward the viewer from her PC setup. An asymmetrical forward lean, a subtle torso twist, her left shoulder naturally advancing with her left arm, her weight shifting forward. Her face turns directly toward the viewer, chin slightly raised, no exaggerated head tilt.

Her RIGHT hand, on the LEFT side of the image, is already pressed against the inner surface of the transparent screen: palm and fingertips visibly touching the same glass plane, subtle flattening at the contact points and faint localized reflections. Her LEFT hand, on the RIGHT side of the image, reaches forcefully toward the viewer as if about to grab them, fingers naturally spread and curling toward a grasp, with a thin silver ring on her left ring finger. It has not yet made contact. Strong perspective and foreshortening create a startling three-dimensional reaching effect. Keep both hands anatomically correct, each with five fingers, connected naturally to their wrists, elbows and shoulders. Do not obscure her face with either hand.

Expression: an intensely affectionate, unsettling yandere smile, genuinely overjoyed yet frighteningly obsessive. Wide-open naturally large anime eyes, pink-purple irises with unmistakable heart-shaped pupils, unwavering direct eye contact, natural eyebrows, flushed cheeks, a broad joyful smile revealing a small natural yaeba canine tooth. Express the unsettling intensity through the smile, stare, close distance and grasping motion, not anger, gore or weapons.

Identity: petite adult woman, seven-head-tall model-like proportions, delicate slender build, moderately rounded fuller bust proportionate to her frame, not oversized. Very fair skin with subtle natural pink undertones. Short outward-flipped bob, heavy bangs, longer face-framing locks, black hair fading into muted dusty-pink tips. Small proportionate ears mostly covered by hair, no ear jewelry.

Outfit: stylish black-dominant jirai-kei gothic-lolita ensemble, roughly 80% black, 15% dusty pink, 5% silver accents. Fitted corset-inspired bodice with a sweetheart neckline and off-the-shoulder design, modest visible neckline and shoulders. Fitted sheer black lace long sleeves with a simple regular lace pattern, restrained frilled cuffs, dusty-pink accents at the neckline ribbon and cuffs. Two-tier frilled mini skirt, black outer frill and dusty-pink inner frill, black lace-trimmed thigh-high socks, a small visible strip of upper thigh. Fully covered appropriately during the forward lean. No underwear exposure. Silver heart choker, small black ribbon and silver heart hair ornament on her left side (image right; provisional interpretation), no earrings, no bracelets. Dusty-pink nails with small black accents. Keep the sleeves and accessories uncluttered.

Background: her dark private bedroom late at night, slightly lived-in, recognizable as a streamer's room. A pink-and-white gaming chair dominates the central background behind her. Bed with plush toys in the left rear; a full-length mirror leaning against the right-side wall, not facing the viewer straight on. A black microphone boom arm extends diagonally from the left monitor-side edge toward the foreground, a small white streaming microphone near her usual speaking position, subordinate to Ria and not blocking her face or hands. Other equipment is only suggested if useful. No cosmetics. The main PC monitor is implied from the viewer side, not prominently depicted.

Lighting: room lights off, the PC monitor is the only light source. Cool white light with a subtle blue and pale violet tint illuminates her face, hands and upper body; the room remains dark. No supplementary RGB, neon, ambient lamps or separate rim light. Preserve her skin, hair and clothing colors. Keep the dark outfit readable through natural shading and reflected monitor light rather than adding a new light source.

Rendering: high-detail 2D anime illustration consistent with Ria's approved style, dimensional yet recognizably anime, refined facial structure, natural soft volume and shadow, layered hair, delicate lace and fabric thickness, strong separation of foreground hands, face, body, chair and distant room. Subtle glass contact reflections and selective background blur. Strong depth without fisheye distortion or inflated head size. Focus on Ria's identity, the two distinct hand actions and the beautiful but frighteningly intense smile. SFW, one continuous image, no text, no collage.
```

## 3. 共通ネガティブ（今回のシーン専用）

独立したnegative prompt入力欄がない場合は、禁止事項として自然言語で入力する。通常マスタ用のclosed mouth、visible teeth禁止、half-lidded指定、ハート瞳禁止は今回適用しない。

```text
different character, identity drift, childlike appearance, childish facial features, chibi, oversized head, disproportionate body, exaggerated bust, long hair, twin tails, ponytail, oversized ears, protruding ears, excessive ear exposure, earrings, ear piercings,
half-lidded eyes, squinting, narrow eyes, cat slit pupils, mixed pupil shapes, averted gaze, angry eyes, glaring, worried eyebrows, furrowed brows, sad expression, oversized fangs, vampire fangs, distorted smile,
swapped left and right hands, both hands pressed flat against glass, both hands reaching without glass contact, hand on chest, extra arms, extra hands, extra fingers, missing fingers, fused fingers, broken wrists, unnatural joints, detached limbs, impossible perspective, extreme fisheye, hand obscuring face, distorted anatomy,
oversized sleeve frills, bell sleeves, detached sleeves, excessive jewelry, garters, exposed underwear, upskirt, nudity, explicit sexual content,
bright room, daylight, supplementary light, neon, RGB lighting, cosmetics, microphone blocking face or hands, prominent monitor frame, smartphone bezel, screen frame, clock, text, logo, watermark, artificial blank margins, letterboxing, character sheet, turnaround, multiple views, collage, split screen, additional people,
gore, blood, weapons, photorealism, live action, full CGI rendering, flat shading without volume, blurry face, low quality
```

## 4. 生成・仕上げ手順（v1.0時点の試験計画）

1. 同一の参照画像・統合プロンプト・ネガティブ・モデル・設定・縦長比率を固定し、独立した3回の試験生成を行う（seedを制御できる場合は変える）。一人一枚、分割なし。利用者が許可した試験環境のみ使用し、勝手に有料サービスに課金しない。
2. モデル名・バージョン、参照の有無、設定、出力寸法、seed（取得可能な場合）を記録。取得できない項目は未取得と記録する。
3. 最終寸法に近い出力を優先。例としてモデルが9:20に対応すれば近似比率として使用できる。最終サイズへの変換は等方リサイズ＋最小限のトリミング、または背景だけの拡張。顔・手指・身体を引き伸ばさない。必要な部分が欠ける場合は構図を見直す。
4. 3枚の結果を下記QAで個別評価し、失敗項目を記録する。一度の成功を安定性と見なさない。変更が必要なら対象の指示だけを修正し、版を上げて再試験する。
5. 採用画像を1320×2868 pxに仕上げ、実機のロック画面で時計と瞳の重なり、丸角、トリミングを確認する。人工的な余白は追加しない。

## 5. 有料生成への移行判定（提案）

初期の運用基準として、独立3枚すべてで以下の必須項目がPASSすることを提案する。これは統計的な品質保証ではなく、課金前の最低限のスクリーニング。作者の合意により変更可能。対象の有料サービス・モデルが未指定のため、費用や設定値・再現性は未確認。サービス変更時は同一プロンプトでの再現性を別途検証する。

| QA項目 | PASS条件 |
|---|---|
| Identity | 凛愛の顔、髪、肌、成人女性としての体格、画風を維持。別キャラ混入なし |
| Expression | 見開いたハート瞳、直視、満面の笑み、自然な八重歯。可愛さと怖さが両立 |
| Hands | 本人右手が画面左でガラスに接触、本人左手が画面右から掴みに来る。左右・指・関節に破綻なし |
| Contact / depth | ガラスへの接触が視認でき、接近中の左手との差と奥行きが成立 |
| Pose / framing | 非対称の前傾途中、中央より少し右、頭部から太腿まで、顔が隠れない |
| Outfit | ハートネック、オフショルダー、黒レース長袖、二層フリル、確定配色。左手薬指リング、ネイル等を可能な範囲で再現。SFW |
| Scene | 暗い自室、ピンク白チェア、左奥のベッドとぬいぐるみ、右壁の姿鏡、左側のマイクが成立 |
| Lighting | 青白〜淡紫のモニター光のみ。顔・手が読め、黒衣装が黒つぶれしない |
| Wallpaper | 一人一枚、全面描画、文字や枠なし。最終出力で瞳と時計の重なり・手指の欠けがない |

第1回探索試験は3枚生成済み。背景・ハート瞳・接近感は概ね成立、髪・衣装・手・表情の仕様逸脱により移行基準未達。実際の内部プロンプト・参照適用・seedは未確認のため厳密な同条件比較ではない。詳細は [試験ログ](RIA_WALLPAPER_TEST_LOG.md) を参照。v1.1は未作成・未実行。課金実行の承認は未取得。
