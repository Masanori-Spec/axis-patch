# AxisPatch — 可変フォントの条件切替設計レビュー

[配布ZIPをダウンロード](./AxisPatch-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


可変フォントで極端な幅・太さなどのインスタンスだけ字形を切り替えたい場合、OpenType GSUB の FeatureVariations で rvrn を利用できます。条件が重なる場合は最初に一致したレコードが有効です。個々の領域を別々に出力するだけではレコードが増え、並び替えの誤りは別の字形を選んでしまいます。

AxisPatchは **2軸の承認済み字形切替グリッドを保ちながら、先勝ち矩形レコード数を最小化する** 有限設計ツールです。小さいグリッド上の正確な探索で、保護済み先頭レコード列とレコード上限を維持します。最少レコード数、同数なら最少軸条件数、さらに同数なら辞書順で決定。領域外・他機能・任意既存フォントの改変は対象外です。

## 使い方

Python 3.10+ と fontTools が必要。実シェーピング検査には HarfBuzz の共有ライブラリ、ラスタ検査は Pillow/RAQM/FreeType、図解再生成は ReportLab。

```sh
python3 axispatch.py examples/studio.json my_review
```

新規出力ディレクトリに plan.json、オフライン review.html、合成 before.ttf を作成。PASS の場合だけ after.ttf を追加します。CLI終了コードは PASS=0、HOLD=3、不正入力またはI/Oエラー=1。既存作品 examples/studio/review.html、examples/card.pdf、examples/native/*.png を直接閲覧できます。

生成フォントは自作幾何学プローブであり、AXIS/BYAX という2個のカスタム軸を持ちます。両軸の設計座標は min=0、default=256、max=512。例えば正規化F2DOT14 tick 8192は設計値384。字形Aを4種類のプローブ形状に切り替え、Xは変更しません。既存フォントの読み込み・改変やデスクトップへのインストールは不要です。

## 入力

- title：1–100文字
- x_edges, y_edges：それぞれ2–5要素の整数。先頭は-16384、末尾は16385（排他的番兵、正規化座標ではない）。間の値は狭義単調増加
- target：最大4×4。行はY小→大、列はX小→大。各セルは base / wide / dense / split
- baseline：現状のレコード列（最大32個）。各レコードは state, x0, x1, y0, y1。座標はグリッドセルの半開区間。実OpenType条件は両端を含む整数範囲に変換。全軸範囲は条件省略
- protected_prefix：変更しない既存レコード列の先頭個数。順序も維持し、完全に隠れていても削除しない
- max_records：総レコード上限（0–32）

条件が一致しないときは base。明示的な base レコードは後続広域レコードを隠すマスクとして機能します。HOLDは保護先頭列が契約グリッドに反する場合、または予算内のグリッド整列矩形列が存在しない場合。連続値やセル境界に整列しない矩形に対する最適性は主張しません。

## 主例と検証

studio：16セル中、denseの2セルが保護先頭レコード、中央2×2はbase、その他はwide。既存の個別設定11レコード／22条件から、保護dense → 中央base → 全域wide の3レコード／4条件へ削減。承認済み全16セルが不変で、実Pillowラスタの16セルも前後完全一致。

repair：誤った全域先勝ちで6セル不適合。4レコードで0に修正（レコード数3→4）。uniform：全範囲の無条件レコード。empty：不要なレコード全削除。ticks：1tick幅と末端1tick領域を含む境界。prefix：隠れた保護レコード保持。pinned、budget_hold：HOLDで置換TTFなし。

ネイティブ検証：実 HarfBuzz 10.2.0で14フォント、2,592座標に対し正規化整数と設計座標APIを用いた5,184シェーピング一致。2軸の各区切りの直前・直後・端点・中点をデカルト積で検査し、実FeatureVariationRecord選択番号も一致。fontToolsで保存TTFの83条件を再読込み。Pillow/RAQMの実ラスタ112セルを独立PUA字形と比較。32同字形の前後ペア（415,744画素）は完全一致。

### アプリ互換性に関する重要な注意

**ticks の分数設計座標では Pillow/RAQM互換性はHOLDです。** 1tick幅のX=-1の列で、正規化および設計座標を直接渡したHarfBuzzは契約どおりですが、Pillowで分数指定した6セル（前後各3）では別字形。6件すべて、設計値を明示的に整数へ切り捨てて設定した場合と画素一致しました。この検証のみでPillow内部の原因は断定しません。整数設計値での比較はすべて一致。異なる参照TTFの同一アウトラインでも一部のFreeTypeラスタ画素差が観測されたため、主たるラスタ一致は同一フォントのrvrn無効PUA参照で確認しています。実際に使用するアプリ／座標経路で再検証してください。

関連公式資料： [OpenType Layout common table formats](https://learn.microsoft.com/en-us/typography/opentype/spec/chapter2)、[rvrn](https://learn.microsoft.com/typography/opentype/spec/features_pt)、[HarfBuzz font API](https://harfbuzz.github.io/harfbuzz-hb-font.html)。

```sh
bash tests/verify_release.sh /absolute/new_proof_directory
```

## 差分・制限

AvarWeftは軸正規化マップ、LigaWeftは合字優先順位、GlyphWitnessは字形検査用見本の選択。AxisPatchは2軸条件矩形の重なりと先勝ち字形選択・保護先頭列を対象とし、出力も別です。新規性や需要を推定するものではありません。

単一のrvrn Feature、単一入力字形の単純置換、4状態、正規化2軸、avarなし、静的アウトラインの合成フォントのみ。実文字列の複数スクリプト、既存フォントの他 Feature との干渉、連続補間形状、他アプリ、GPU・インストール済フォント環境の表示は未検証。最適性は指定セル境界と有限候補内でのみ成立します。MIT、合成データのみ。

独立逆順ペイント総当たり：794例（510 PASS、284 HOLD）、12,165,732遷移、351,156実色グリッド状態で完全な最適解と同順序を照合済み。14不正入力を拒否。詳しくは VERIFICATION.md。
