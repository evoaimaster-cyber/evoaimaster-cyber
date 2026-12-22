# AI支援工房｜ロボット・FAとAIアプリ開発

ロボット・FAの上流エンジニアとして、自動化の企画・構想、機構の3D CAD設計、ロボットのプログラミングに携わってきました。ロボットシミュレーターに携わった経験は20年です。

[**R-SIMでロボットと治具の干渉を確認する**](https://bizai-evo.com/cad-robot/r-sim/)　｜　[**ロボット・FAと3D設備の作例**](https://github.com/evoaimaster-cyber/MLR-SIM)　｜　[**積算-Evo｜サービスのご案内**](https://sekisan.bizai-evo.com/)

## 積算-Evo｜サービス開始

**ビズアイ-エボ：AI支援工房**では、工務店・リフォーム会社向けの建築積算・CAD製図・パース・3D制作の請負サービスを開始しました。

[**積算-Evo 公式サイト・ご相談**](https://sekisan.bizai-evo.com/)　｜　[**3Dウォークスルー作例を見る**](https://sekisan.bizai-evo.com/examples.html)

### サービス内容

| サービス | ご依頼内容・納品物 | 料金（暫定） |
|---|---|---|
| [積算・数量拾い](https://sekisan.bizai-evo.com/#estimate) | 図面の全項目または指定工種・項目の数量拾い。計算根拠付きの数量表・数量内訳書（Excel）。PDF図面の場合は拾い図（JWW・DXF）も納品。 | **今なら1フロア・1工種＝1,000円** |
| [PDF図面の再製図](https://sekisan.bizai-evo.com/#redraw) | PDFの平面図・立面図などをJw_cadで再製図し、JWW・DXFで納品。 | 1枚300円 |
| [スケッチ・写真・古い図面からの図面化](https://sekisan.bizai-evo.com/#sketch) | 手描きの間取り、現場写真、古い図面から編集できる図面を作成。JWW・DXFで納品。 | 1枚500円 |
| [Blenderで3D化](https://sekisan.bizai-evo.com/#rdModel) | 当社で1棟分の再製図を終えた建物を3D化。編集用の .blend データを納品。 | 追加5,000円／棟 |
| [図面からのパース](https://sekisan.bizai-evo.com/#planPerspective) | 住宅・店舗の内観・外観を、ご希望の画風（写実風・モノクロ・水彩）で制作。 | 3枚7,500円～（税込） |
| [3Dウォークスルー](https://sekisan.bizai-evo.com/#studio) | スマホやPCのブラウザーで建物内を歩いて見回せる3D。作業工程の順次表示にも対応し、ご希望により .blend データも納品。 | パース制作後に追加7,500円（税込） |
| [SNSショート動画](https://sekisan.bizai-evo.com/#shortVideo) | パース・3Dウォークスルーやお持ちの素材からSNS向けの縦型動画を制作。MP4で納品。 | 個別見積（単品） |
| [外観ラフ寸法からのパース](https://sekisan.bizai-evo.com/#photo) | 敷地・建物の概略寸法をもとに外観パースを制作。 | ご相談 |
| [画像アップスケール](https://sekisan.bizai-evo.com/#wallart) | 個人の方も、AI画像・写真・制作パース・所蔵ARTをポスター・店頭POP・壁パネル用の大判印刷データに拡大。300dpi対応。A0以上は仕上がり寸法に応じてご相談。印刷用画像データはGmailで納品（ZIP添付／Google Drive共有）。相談先 [evoai.master@gmail.com](mailto:evoai.master@gmail.com)。 | **1,000円～**（持込＋1,000円／点）　[料金表](https://sekisan.bizai-evo.com/wall-prices.html) |

正式な料金・納期は資料とご依頼範囲を確認してからご案内します。初回のメールに図面・仕様書・御社指定のフォーマットを添付してお送りいただけます。クラウドワークスなどからのご依頼にも対応します。

**ご相談は [積算-Evo](https://sekisan.bizai-evo.com/) または [info@bizai-evo.com](mailto:info@bizai-evo.com) へ。**

## ロボット・FAとAIアプリ開発

SIerを経営していたときには、オリジナルの搬送ロボットを自ら3D CADで設計し、製作から納品まで担当しました。メーカーの技術アドバイザーも経験しています。

現在は、ロボットシミュレーターのほか、AIを使った業務向けWebアプリや画像処理ツールを開発しています。

## 新作｜操作盤とPLC回路で動かす 3D 装置セル：FreeCAD + MLR-SIM + PLCedi-B（自作アプリ）

FreeCAD（無料）とオリジナルソフト「MLR-SIM」で設計した3Dの装置セルを、自作アプリ「PLCedi-B」の電気回路（ラダー）と操作盤で動かします。装置の動きはすべて回路に従い、3D画面とつながっています。メカ設計・回路設計・操作盤設計はAIが行い、人は指導と改善の指示を出します。設計工数と現地導入工数の削減がねらいです。

- [詳細説明（PDF）](https://bizai-evo.com/PLCedi-B/MLR-SIM_PLCedi_PR.pdf)
- [実演動画（MP4）](https://bizai-evo.com/Movi/PLCedi-B_demo.mp4)
- [note記事](https://note.com/rob_ai_master/n/n49d931a92146)

## 実装アプリ：PLCedi：ラダー回路・操作盤・サーボ設定とZ世代教育機能付き

LD回路の編集、操作盤の作成、サーボ設定と動作の模擬をまとめたWindowsアプリです。12課題のミッション、段階別の練習装置、お手本の回路、用語35語を備えています。

AIとの相談、回路や部品の提案、ノウハウ帳、確認と承認の記録を実装しています。画像の貼り付けや、Claude Code・Codexなどの外部AIツールからのMCP接続機能も追加しています。実際のAIとWindows EXEを通した最終確認は残っています。

- [詳細説明（PDF）](https://bizai-evo.com/pdf/PLCedi_PR_v1r2.pdf)
- [スライド説明（PDF）](https://bizai-evo.com/pdf/PLCedi_Slide.pdf)
- [説明動画（MP4）](https://bizai-evo.com/Movi/PLCedi_PR_Mov.mp4)
- [note記事](https://note.com/rob_ai_master/n/na425622dc891)
- [最新の開発情報](https://github.com/evoaimaster-cyber/PLCedi)

## Jw_cad × AI｜建築積算・施工計画書の作成支援

外部仕上の数量積算で、Jw_cadによる製図・計測からExcelの数量調書・内訳書・質疑書の作成までを試行しました。改修工事の数量拾いや、新築・改修工事の施工計画書作成への活用案も紹介しています。

[建築積算の試行内容と施工計画書の作成支援について](https://github.com/evoaimaster-cyber/evoaimaster-cyber/blob/main/Jw-CAD-AI-Estimation.md)

[積算の請負から始まる施工未来予想図（PDF）](https://bizai-evo.com/pdf/AI%E3%81%A83D%E3%81%A7%E6%8B%93%E3%81%8F%E6%AC%A1%E4%B8%96%E4%BB%A3%E5%BB%BA%E7%AF%89%E7%A9%8D%E7%AE%97.pdf)。図面をもとに、着工前に各工程の完了状態を見比べる活用例を紹介しています。

[図面から作る施工と業務の未来予想図（PDF）](https://github.com/evoaimaster-cyber/evoaimaster-cyber/blob/main/assets/publications/drawing-to-construction-and-work-forecast.pdf)。サッシや照明のメーカー名・品番、造作材の仕様を、予想図の該当する部材にひも付ける活用案を紹介しています。

## 建築パースデザイン｜庭を望む書斎

Jw_cadの平面図をもとに、12㎡の書斎を入口から見た内観パースにしました。昼の木漏れ日と、夕方の手元灯や書棚の明かりを、同じ視点で見比べられます。

| 昼景 | 夕景 |
| :---: | :---: |
| [![窓辺の机と読書椅子に木漏れ日が差す書斎](https://raw.githubusercontent.com/evoaimaster-cyber/evoaimaster-cyber/main/assets/garden-study/study-day.jpg)](https://github.com/evoaimaster-cyber/evoaimaster-cyber/blob/main/Jw-CAD-Perspective.md) | [![手元灯と棚下照明を点けた夕方の書斎](https://raw.githubusercontent.com/evoaimaster-cyber/evoaimaster-cyber/main/assets/garden-study/study-dusk.jpg)](https://github.com/evoaimaster-cyber/evoaimaster-cyber/blob/main/Jw-CAD-Perspective.md) |

[平面図と内観パースを見る｜AIを使ったオリジナル作例](https://github.com/evoaimaster-cyber/evoaimaster-cyber/blob/main/Jw-CAD-Perspective.md)

[ブラウザーで書斎の360度ツアーを開く](https://bizai-evo.com/3d/%E6%9B%B8%E6%96%8E_%E3%83%AC%E3%83%B3%E3%83%80%E3%83%AA%E3%83%B3%E3%82%B0360%E5%BA%A6%E3%83%84%E3%82%A2%E3%83%BC.html)。マウスや矢印キーで6地点を巡り、各地点で室内を見回せます。

## 実装アプリ：SEO/GEO/AIO診断改善・LP Coding・SNS診断改善

**Audit2Build**

- [WebAPP](https://app.audit2build.com/)
- [紹介Page](https://audit2build.com/)

## 動画アプリの紹介

- [紹介動画（MP4）](https://bizai-evo.com/Movi/StoryVideosCreatedwithAI.mp4)
- [PDF説明](https://bizai-evo.com/pdf/StoryVideosCreatedwithAI.pdf)
- [note記事](https://note.com/rob_ai_master/n/n9b6b66183a28)

## ロボットシミュレーション

**MR-SIM Concept｜協働ロボットを軸にした3D構想設計**  
ワークや作業条件をもとに、治具と設備の配置、作業者と協働ロボットの分担を3Dで検討します。省力化・省人化の初回構想を早く提示し、見積や打ち合わせにつなげます。  
[MR-SIM Concept](https://github.com/evoaimaster-cyber/cad-robot-cell-builder-pr/blob/main/MR-SIM-Concept.md)

**MLR-SIM｜AI支援でLadder回路の作成を早める**  
メカ・ロボット・操作盤・PLC回路・サーボ設定をつなぐ設備シミュレーターを開発しています。機械設計にFreeCADを使い、自作アプリ「PLCedi-B」の回路・操作盤とつないで装置セルを動かします。AIが設計をアシストし、ラダー回路の構築や動作確認にかかる工数を減らすことが目的です。  
https://bizai-evo.com/pdf/MLR-SIM_Mechanical&ControlCircuitSimulation.pdf

**AR-SIM｜フィジカルAIの研究と将来の実装**  
自律ロボットが周囲を観測し、その情報を動作にどうつなげるかを研究しています。FreeCADとBlenderを使い、機体と作業環境を一緒に検討できるシミュレーション環境を開発しています。将来、研究した手法をロボットに実装して検証することを目指しています。  
https://bizai-evo.com/pdf/AR-SIM__Autonomous_Robot_Simulation_PR_261103.pdf

## AIアプリ

- **QGA Scaler** — 複数の超解像モデルで画像を拡大し、元画像と並べて比較できるWindowsアプリ。

ポートフォリオ  
https://bizai-evo.com/portfolio/

note  
https://note.com/rob_ai_master/
