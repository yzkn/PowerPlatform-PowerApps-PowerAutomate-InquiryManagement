# PowerPlatform-PowerApps-PowerAutomate-InquiryManagement

Power Apps と Power Automate で実装した問い合わせ管理システム

問い合わせ (`Inquiry`) と、そのやり取り (`Message`) を Microsoft Dataverse に登録し、担当者、回答期限、状況を管理します。ソリューション名は `Shimpu` です。

![優先度の高い順に並べた問い合わせの一覧](Images/view.png)

| 詳細 | 編集 | 削除の確認 |
| --- | --- | --- |
| ![問い合わせの詳細](Images/detail.png) | ![担当者と回答期限の入力](Images/edit.png) | ![削除の確認](Images/delete.png) |

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Shimpu_1_1_0_0.zip](Solutions/Shimpu_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Solutions/Shimpu_1_0_0_0.zip](Solutions/Shimpu_1_0_0_0.zip) | 以前のバージョン |

ソリューションには、次のものが含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| モデル駆動型アプリ | `Shimpu` | 問い合わせ、メッセージ、マスターの管理 |
| キャンバスアプリ | `Inquiries` | 問い合わせの検索、登録、編集、削除 |
| キャンバスアプリ | `ShimpuUsers` | 問い合わせの発行者の検索、登録、編集、削除 |
| テーブル | `Inquiry` | 問い合わせ |
| テーブル | `Message` | 問い合わせについてのやり取りと、その時点の `Status` |
| テーブル | `ShimpuStatus`、`ShimpuPriority`、`ShimpuCatergory`、`ShimpuSystem`、`ShimpuApplication`、`ShimpuTag`、`ShimpuUser` | 状況、優先度、分類、対象のシステムとアプリケーション、タグ、発行者のマスター |
| クラウドフロー | `MessageToInquiry（自動）` | 最新の `Message` の `Status` を、問い合わせに自動で反映する |
| クラウドフロー | `MessageToInquiry` | 選択した `Message` の問い合わせに、最新の `Status` を手動で反映する |
| 接続参照 | `Shimpu commondataserviceforapps` | フローが使用する Microsoft Dataverse の接続 |

## 導入

1. [Solutions/Shimpu_1_1_0_0.zip](Solutions/Shimpu_1_1_0_0.zip) をインポートし、Microsoft Dataverse の接続を選択します。
2. すべてのカスタマイズを公開します。
3. 2 つのフローがオンになっていることを確認します。
4. モデル駆動型アプリ `Shimpu` で、`ShimpuStatus` と `ShimpuPriority` のマスターを登録します。`SortOrder` には並び順を入力します。値の小さいものが先に表示されます。
5. 対応の終わりを表す `ShimpuStatus` (「完了」など) を開き、[完了とみなす] を [はい] にします。
6. 利用者にアプリを共有し、テーブルの行を参照、作成、更新、削除できるセキュリティロールを割り当てます。

以前のバージョンから更新する場合も、同じ手順でインポートします。`ShimpuStatus` の登録済みの行は [完了とみなす] が空のため、手順 5 を実行するまで、完了した問い合わせも「未対応」のビューに表示されます。

`Shimpu_1_0_0_0.zip` は、ソリューションに含まれないテーブル `new_inquirymessage` を必要とするため、このテーブルがない環境にはインポートできません。

## 仕様

### 問い合わせのビュー

モデル駆動型アプリ `Shimpu` の `Inquiries` で選択します。どのビューも、[完了とみなす] が [はい] の `Status` の問い合わせを除きます。`Status` が空の問い合わせは、完了していないものとして扱います。

| ビュー | 表示する問い合わせ | 並び順 |
| --- | --- | --- |
| 未対応 | 完了していないすべての問い合わせ | 作成日の古い順 |
| 自分の担当 | 担当者がサインイン中のユーザーのもの | 回答期限の早い順 |
| 期限切れ | 回答期限が昨日以前のもの | 回答期限の早い順 |
| 優先度の高い順 | `Priority` が入力されているもの | `Priority` の `SortOrder` の小さい順 |

担当者は、`ShimpuUser` ではなく Dataverse のユーザーから選択します。

### Status の反映

- 問い合わせと `Status` を入力した `Message` を追加すると、フロー `MessageToInquiry（自動）` が、その `Status` を問い合わせに反映します。`Message` の `Status` または問い合わせを変更したときも同じです。
- 反映するのは、`Status` が入力された最新の `Message` だけです。古い `Message` を変更しても、問い合わせの `Status` は変わりません。
- フローをオンにする前に登録した `Message` などを反映するには、モデル駆動型アプリの `Messages` で行を選択し、[フロー] メニューの [MessageToInquiry] を実行します。
- 反映に失敗した場合は、Power Automate でフローの実行履歴を確認します。アプリの画面には表示されません。

### 保存と削除

2 つのキャンバスアプリに共通の動作です。

- 保存に失敗した場合は、理由を表示します。入力した内容は画面に残ります。
- 削除する前に、対象の名前を示して確認します。削除に失敗した場合は、行が残っていることが分かるように詳細画面を閉じません。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
