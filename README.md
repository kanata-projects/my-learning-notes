# My Learning Notes — AIと育てる専門的な学習ライブラリ

宗教、政治、金融、起業、会社、科学技術などを、**短いチャット要約でなく、自分で読み直せる体系的・詳細な教材**として蓄積するPrivateリポジトリ。

## 使い方
1. 普段はChatGPTで自由に質問・議論・計算しながら学ぶ。
2. 保存したいときだけ **「学習を保存して」** と送る。
3. GitHub接続が利用できるAIがこのリポジトリの規約を読み、既存教材の検索・詳細な執筆・出典確認・統合・索引更新・コミットを行う。
4. 結果として保存した教材リンク、変更概要、検証状況の報告を受け取る。
5. 後日「〇〇を復習したい」「前に学んだ〇〇を教えて」と依頼できる。

**重要**：この短縮指示を別のChatGPTチャットでも安定して認識させるには、下記のプロジェクト指示をChatGPT側へ設定する必要があります。GitHubのAGENTS.md単独ではChatGPTの全チャットに自動適用されません。接続・権限が利用できない場合は保存できません。過去の別チャットを自動ですべて取得する仕組みでもありません。

### ChatGPT「勉強」プロジェクトへの設定文（コピー用）
> このプロジェクトではGitHubリポジトリ `so-o110/my-learning-notes` を学習知識ベースにします。通常の会話では自動保存せず、ユーザーが「学習を保存して」と言った場合にだけGitHubの `AGENTS.md` と参照先の規約を読み、現在参照できる会話を詳細な学習教材へ再構成して、既存資料に統合し保存してください。通常の作成・追記・目次修正は承認不要です。削除・大規模再編成・重要な主張の不確かな書換え・公開設定変更は確認してください。保存結果と未検証事項を報告し、接続できなければ正直に伝えてください。

## 分野
| 領域 | 教材の索引 |
| --- | --- |
| 宗教・哲学 | [religion](notes/religion/README.md) |
| 政治・法律・国際関係 | [politics](notes/politics/README.md) |
| 金融・経済 | [finance](notes/finance/README.md) |
| 起業・事業開発 | [entrepreneurship](notes/entrepreneurship/README.md) |
| 会社・経営 | [business](notes/business/README.md) |
| 科学技術 | [science-technology](notes/science-technology/README.md) |
| その他 | [other](notes/other/README.md) |

## ルールと設計
- [AGENTS.md](AGENTS.md)：起動と権限の基本ルール
- [WORKFLOW.md](WORKFLOW.md)：学習・保存・復習の手順
- [QUALITY_STANDARDS.md](QUALITY_STANDARDS.md)：専門教材の品質基準
- [TAXONOMY.md](TAXONOMY.md)：分野分類と重複の統合
- [NOTE_TEMPLATE.md](NOTE_TEMPLATE.md)：教材のMarkdown雛形
- [REVIEW_POLICY.md](REVIEW_POLICY.md)：復習の進め方
- [inbox](inbox/README.md)：未整理のメモ
- [learning-log](learning-log/README.md)：学習履歴
- [reviews](reviews/README.md)：復習結果と弱点

## 運用上の注意
Private設定を維持し、秘密情報や不要な個人情報は保存しない。根拠・出典・情報時点を明記し、未確認事項は未確認と書く。詳しさと正確性を優先し、長さを目的としない。
