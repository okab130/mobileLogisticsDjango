# 酒類卸配送業務 シーケンス図

## 1. 入荷業務シーケンス図

```plantuml
@startuml 入荷業務シーケンス
title 入荷業務フロー

actor "入荷担当者" as Staff
participant "スマホアプリ" as App
participant "配送管理システム" as DeliverySys
participant "倉庫管理システム(WMS)" as WMS
participant "在庫DB" as InventoryDB
participant "発注システム" as OrderSys

== 入荷予定確認 ==
Staff -> App: ログイン
App -> DeliverySys: 認証要求
DeliverySys --> App: 認証成功

Staff -> App: 入荷予定一覧表示
App -> DeliverySys: 入荷予定取得要求
DeliverySys -> OrderSys: ASN(事前出荷通知)取得
OrderSys --> DeliverySys: ASN情報
DeliverySys --> App: 入荷予定リスト
App --> Staff: 表示(発注番号、商品、数量、到着予定日時)

== 入荷検品 ==
note over Staff, InventoryDB: トラック到着・荷下ろし開始

Staff -> App: 入荷検品開始(発注番号スキャン)
App -> DeliverySys: 検品セッション開始
DeliverySys -> WMS: 検品開始通知
WMS --> DeliverySys: セッションID発行
DeliverySys --> App: 検品画面表示

loop 商品ごとに検品
    Staff -> App: 商品バーコードスキャン
    App -> DeliverySys: 商品コード送信
    DeliverySys -> OrderSys: 発注明細照合
    
    alt 発注商品と一致
        OrderSys --> DeliverySys: 照合OK、予定数量
        DeliverySys --> App: 数量入力画面表示
        Staff -> App: 実数量入力
        
        alt 数量一致
            App --> Staff: OK表示(緑)
        else 数量不一致
            App --> Staff: 差異警告(黄)
            Staff -> App: 差異理由選択(破損/不足/過剰)
            App -> DeliverySys: 差異報告
            DeliverySys -> WMS: 差異記録
        end
        
    else 発注外商品
        OrderSys --> DeliverySys: 照合NG
        DeliverySys --> App: 未発注商品警告(赤)
        Staff -> App: 対応選択(返品/保留/受入)
        App -> DeliverySys: 例外処理記録
    end
end

== 入荷確定 ==
Staff -> App: 検品完了
App -> DeliverySys: 検品結果送信
DeliverySys -> WMS: 入荷確定要求

WMS -> InventoryDB: トランザクション開始
WMS -> InventoryDB: 在庫数量更新(加算)
WMS -> InventoryDB: ロット情報登録(製造日、賞味期限)
WMS -> InventoryDB: 入荷履歴記録
WMS -> InventoryDB: コミット
InventoryDB --> WMS: 更新完了

WMS -> DeliverySys: ロケーション割当(棚番号)
DeliverySys --> App: 格納指示表示

Staff -> App: 格納完了報告
App -> DeliverySys: 格納完了
DeliverySys -> WMS: 格納確認
WMS -> InventoryDB: ロケーション情報更新
InventoryDB --> WMS: 完了

DeliverySys -> OrderSys: 入荷完了通知
DeliverySys --> App: 入荷業務完了

note over Staff, InventoryDB: 入荷伝票印刷(オプション)

@enduml
```

---

## 2. 保管業務シーケンス図

```plantuml
@startuml 保管業務シーケンス
title 保管・在庫管理フロー

actor "倉庫管理者" as Manager
participant "管理画面(PC)" as WebUI
participant "配送管理システム" as DeliverySys
participant "倉庫管理システム(WMS)" as WMS
participant "在庫DB" as InventoryDB
participant "アラート通知" as Alert

== リアルタイム在庫監視 ==
Manager -> WebUI: ダッシュボードアクセス
WebUI -> DeliverySys: 在庫状況取得
DeliverySys -> WMS: 在庫照会
WMS -> InventoryDB: 在庫数量・ロケーション取得
InventoryDB --> WMS: 在庫データ
WMS --> DeliverySys: 在庫サマリ
DeliverySys --> WebUI: ダッシュボード表示

note over WebUI: 在庫数量、回転率\n滞留在庫、デッドストック\nロケーション稼働率

== 賞味期限管理 ==
loop 定期監視(1日1回)
    WMS -> InventoryDB: 賞味期限照会
    InventoryDB --> WMS: 期限リスト
    
    alt 期限切迫商品検出(30日以内)
        WMS -> Alert: アラート生成
        Alert -> Manager: メール/プッシュ通知
        Manager -> WebUI: 対象商品確認
        WebUI -> DeliverySys: 賞味期限切迫リスト
        DeliverySys -> WMS: 対象商品抽出
        WMS --> DeliverySys: 商品明細(ロット、残日数)
        DeliverySys --> WebUI: 一覧表示
        
        Manager -> WebUI: 処分方法選択(値引/廃棄/返品)
        WebUI -> DeliverySys: 処分指示
        DeliverySys -> WMS: ステータス更新
        WMS -> InventoryDB: 処分フラグ設定
    end
end

== 在庫移動(ロケーション変更) ==
Manager -> WebUI: 在庫移動指示
WebUI -> DeliverySys: 移動元・移動先入力
DeliverySys -> WMS: 移動可否チェック
WMS -> InventoryDB: ロケーション空き確認
InventoryDB --> WMS: 確認結果

alt 移動可能
    WMS --> DeliverySys: 移動許可
    DeliverySys --> WebUI: 移動伝票発行
    
    note over Manager: 実作業(商品移動)
    
    Manager -> WebUI: 移動完了報告
    WebUI -> DeliverySys: 完了通知
    DeliverySys -> WMS: ロケーション更新要求
    WMS -> InventoryDB: トランザクション開始
    WMS -> InventoryDB: 移動元在庫減算
    WMS -> InventoryDB: 移動先在庫加算
    WMS -> InventoryDB: 移動履歴記録
    WMS -> InventoryDB: コミット
    InventoryDB --> WMS: 完了
    WMS --> DeliverySys: 更新完了
    DeliverySys --> WebUI: 完了メッセージ
else 移動不可
    WMS --> DeliverySys: エラー(ロケーション満杯)
    DeliverySys --> WebUI: エラー表示
end

== 棚卸処理 ==
Manager -> WebUI: 棚卸開始
WebUI -> DeliverySys: 棚卸計画作成
DeliverySys -> WMS: 棚卸モード開始
WMS -> InventoryDB: 棚卸開始時在庫スナップショット
InventoryDB --> WMS: スナップショット完了

note over Manager: 実地棚卸(スマホアプリで検品)

Manager -> WebUI: 棚卸結果入力
WebUI -> DeliverySys: 実在庫データ
DeliverySys -> WMS: 差異分析
WMS -> InventoryDB: 帳簿在庫 vs 実在庫
InventoryDB --> WMS: 差異リスト

alt 差異あり
    WMS --> DeliverySys: 差異詳細
    DeliverySys --> WebUI: 差異一覧表示(過不足)
    Manager -> WebUI: 差異原因入力(盗難/誤出荷/システムエラー)
    WebUI -> DeliverySys: 原因記録
    DeliverySys -> WMS: 在庫調整承認
    WMS -> InventoryDB: 在庫数量修正
    WMS -> InventoryDB: 棚卸履歴記録
end

WMS -> InventoryDB: 棚卸完了
DeliverySys --> WebUI: 棚卸レポート出力

@enduml
```

---

## 3. 出荷業務シーケンス図

```plantuml
@startuml 出荷業務シーケンス
title 出荷・配送実行フロー

actor "出荷担当者" as PickStaff
actor "配送員" as Driver
participant "スマホアプリ" as App
participant "配送管理システム" as DeliverySys
participant "倉庫管理システム(WMS)" as WMS
participant "在庫DB" as InventoryDB
participant "顧客システム" as CustomerSys
participant "GPS追跡" as GPS

== 受注・出荷指示 ==
CustomerSys -> DeliverySys: 受注データ送信(EOS/EDI)
DeliverySys -> DeliverySys: 在庫引当チェック
DeliverySys -> WMS: 引当可否照会
WMS -> InventoryDB: 引当可能在庫検索(FIFO/FEFO)
InventoryDB --> WMS: 引当候補(ロット、ロケーション)

alt 在庫あり
    WMS --> DeliverySys: 引当OK
    DeliverySys -> InventoryDB: 引当在庫確保(ステータス:引当済)
    DeliverySys -> WMS: ピッキングリスト生成
    WMS --> DeliverySys: ピッキングリスト
    DeliverySys -> App: 出荷指示通知
    App --> PickStaff: プッシュ通知
else 在庫不足
    WMS --> DeliverySys: 引当NG(不足数量)
    DeliverySys -> CustomerSys: 欠品通知
    note over DeliverySys: 分納/代替品提案
end

== ピッキング作業 ==
PickStaff -> App: 出荷指示一覧確認
App -> DeliverySys: 出荷指示取得
DeliverySys -> WMS: ピッキングリスト送信
WMS --> DeliverySys: 商品・ロケーション情報
DeliverySys --> App: ピッキングリスト表示

PickStaff -> App: ピッキング開始
App -> DeliverySys: ピッキングセッション開始
DeliverySys -> WMS: セッションID発行

loop 商品ごと
    App --> PickStaff: 次の商品・ロケーション表示
    note over PickStaff: ロケーション移動
    
    PickStaff -> App: ロケーションバーコードスキャン
    App -> DeliverySys: ロケーション確認
    DeliverySys -> WMS: ロケーション照合
    
    alt 正しいロケーション
        WMS --> DeliverySys: 照合OK
        DeliverySys --> App: 商品スキャン指示
        
        PickStaff -> App: 商品バーコードスキャン
        App -> DeliverySys: 商品コード送信
        DeliverySys -> WMS: 商品照合
        
        alt 正しい商品
            WMS --> DeliverySys: 照合OK
            DeliverySys --> App: 数量入力
            PickStaff -> App: ピッキング数量入力
            App -> DeliverySys: ピッキング実績
            DeliverySys -> WMS: ピッキング記録
            WMS -> InventoryDB: 在庫引当更新
            App --> PickStaff: OK(緑) / 次へ
        else 商品誤り
            WMS --> DeliverySys: 照合NG
            DeliverySys --> App: エラー表示(赤)
            App --> PickStaff: 再スキャン指示
        end
        
    else ロケーション誤り
        WMS --> DeliverySys: 照合NG
        DeliverySys --> App: ロケーションエラー(赤)
        App --> PickStaff: 正しいロケーション表示
    end
end

PickStaff -> App: ピッキング完了
App -> DeliverySys: ピッキング完了報告
DeliverySys -> WMS: ピッキング完了

== 梱包・出荷検品 ==
WMS -> App: 検品指示送信
App --> PickStaff: 検品画面表示

PickStaff -> App: 梱包バーコードスキャン(送り状)
loop 梱包内商品
    PickStaff -> App: 商品スキャン
    App -> DeliverySys: 梱包検品
    DeliverySys -> WMS: 出荷明細照合
    
    alt 照合OK
        WMS --> DeliverySys: 検品OK
        App --> PickStaff: OK表示
    else 商品過不足
        WMS --> DeliverySys: 検品NG
        App --> PickStaff: エラー表示
        PickStaff -> App: 修正対応
    end
end

PickStaff -> App: 検品完了
App -> DeliverySys: 出荷確定要求
DeliverySys -> WMS: 出荷確定
WMS -> InventoryDB: トランザクション開始
WMS -> InventoryDB: 在庫数量減算
WMS -> InventoryDB: 出荷履歴記録
WMS -> InventoryDB: ステータス更新(出荷済)
WMS -> InventoryDB: コミット
InventoryDB --> WMS: 完了
WMS --> DeliverySys: 出荷完了

DeliverySys -> App: 配送指示送信(配送員用アプリ)

== 配送実行 ==
Driver -> App: 配送ルート確認
App -> DeliverySys: 配送計画取得
DeliverySys --> App: 配送先リスト(最適ルート順)
App --> Driver: 地図表示 + ナビ連携

loop 配送先ごと
    note over Driver: 配送先へ移動
    
    App -> GPS: 位置情報取得
    GPS --> App: 現在地
    App -> DeliverySys: 位置情報送信(30秒ごと)
    DeliverySys -> CustomerSys: 配送状況更新
    
    alt 配送先到着
        App --> Driver: 到着通知
        Driver -> App: 到着ボタンタップ
        App -> DeliverySys: 到着報告(位置・時刻)
        
        note over Driver: 荷物渡し・検品
        
        Driver -> App: 納品確認(顧客サイン/写真)
        App -> DeliverySys: 納品エビデンス送信
        DeliverySys -> CustomerSys: 納品完了通知
        CustomerSys --> DeliverySys: 受領確認
        
        DeliverySys -> InventoryDB: 配送実績記録
        DeliverySys --> App: 次の配送先表示
        
    else 不在/持ち戻り
        Driver -> App: 不在理由入力
        App -> DeliverySys: 不在報告
        DeliverySys -> CustomerSys: 不在通知
        DeliverySys -> InventoryDB: 持ち戻り在庫登録
    end
end

Driver -> App: 配送完了報告
App -> DeliverySys: 全配送完了
DeliverySys -> WMS: 配送実績確定
DeliverySys -> CustomerSys: 請求データ送信

note over DeliverySys: 酒税計算・請求処理\n売上計上・債権管理

@enduml
```

---

## 4. 例外処理シーケンス図

```plantuml
@startuml 例外処理シーケンス
title 緊急配送・返品・クレーム処理フロー

actor "営業担当" as Sales
actor "配送員" as Driver
participant "スマホアプリ" as App
participant "配送管理システム" as DeliverySys
participant "倉庫管理システム(WMS)" as WMS
participant "在庫DB" as InventoryDB
participant "顧客" as Customer

== 緊急配送依頼 ==
Customer -> Sales: 緊急配送依頼(電話/メール)
Sales -> DeliverySys: 緊急オーダー登録
DeliverySys -> WMS: 即時引当要求
WMS -> InventoryDB: 在庫確認

alt 在庫あり
    WMS --> DeliverySys: 引当OK
    DeliverySys -> Driver: 緊急配送通知(プッシュ)
    Driver -> App: 緊急指示確認
    App -> DeliverySys: 受諾/拒否
    
    alt 受諾
        DeliverySys -> WMS: 緊急ピッキング指示
        note over WMS: 通常の出荷フロー(優先処理)
        DeliverySys --> Customer: 配送予定通知(SMS/メール)
    else 拒否
        DeliverySys -> Sales: 対応不可通知
        Sales -> Customer: 代替案提示
    end
else 在庫なし
    WMS --> DeliverySys: 在庫不足
    DeliverySys -> Sales: 欠品通知
    Sales -> Customer: 納期遅延説明
end

== 返品処理 ==
Customer -> Driver: 返品依頼(配送時)
Driver -> App: 返品理由入力(破損/誤配/期限切迫)
App -> DeliverySys: 返品申請
DeliverySys -> Sales: 承認依頼

alt 承認
    Sales -> DeliverySys: 返品承認
    DeliverySys -> App: 承認通知
    Driver -> App: 返品商品スキャン
    App -> DeliverySys: 返品商品登録
    
    note over Driver: 返品商品回収
    
    Driver -> App: 回収完了
    App -> DeliverySys: 回収報告(写真添付)
    DeliverySys -> WMS: 返品入荷予定登録
    
    note over WMS: 倉庫帰着後、返品検品
    
    WMS -> InventoryDB: 返品在庫処理
    alt 再販可能
        InventoryDB --> WMS: 通常在庫へ
    else 廃棄対象
        InventoryDB --> WMS: 廃棄在庫へ
    end
    
    DeliverySys -> Customer: 返品受付完了・返金処理
    
else 却下
    Sales -> DeliverySys: 返品却下
    DeliverySys -> App: 却下通知
    App --> Driver: 却下理由表示
    Driver -> Customer: 説明・代替案提示
end

== クレーム対応 ==
Customer -> Sales: クレーム申告(商品破損/誤配/遅延)
Sales -> DeliverySys: クレーム登録
DeliverySys -> DeliverySys: 配送履歴・エビデンス確認

alt 配送責任
    DeliverySys -> WMS: 代替品出荷指示
    WMS -> InventoryDB: 緊急引当
    DeliverySys -> Driver: 再配送指示
    Driver -> App: 再配送受諾
    
    note over Driver: 代替品配送
    
    Driver -> Customer: 代替品納品 + 謝罪
    Driver -> App: 配送完了報告
    App -> DeliverySys: 完了報告
    DeliverySys -> Sales: クレーム対応完了
    Sales -> Customer: フォローアップ
    
else 顧客都合
    DeliverySys --> Sales: 配送記録OK(証跡あり)
    Sales -> Customer: 説明・調整
end

DeliverySys -> InventoryDB: クレーム履歴記録(分析用)

@enduml
```

---

## 5. システム統合シーケンス図

```plantuml
@startuml システム統合シーケンス
title 配送管理システム 全体統合フロー

participant "顧客システム\n(EOS/EDI)" as CustomerSys
participant "配送管理システム\n(Django)" as DeliverySys
participant "倉庫管理システム\n(WMS)" as WMS
participant "在庫DB\n(PostgreSQL)" as InventoryDB
participant "会計システム" as AccountingSys
participant "酒税計算エンジン" as TaxEngine
participant "GPS追跡サービス" as GPS
participant "通知サービス\n(Email/SMS)" as Notification

== 受注から請求までの統合フロー ==

CustomerSys -> DeliverySys: 受注データ送信(API/EDI)
activate DeliverySys
DeliverySys -> DeliverySys: 受注データ検証

DeliverySys -> TaxEngine: 酒税計算依頼
activate TaxEngine
TaxEngine --> DeliverySys: 酒税額
deactivate TaxEngine

DeliverySys -> AccountingSys: 債権チェック(与信枠)
activate AccountingSys
AccountingSys --> DeliverySys: 与信OK/NG
deactivate AccountingSys

alt 与信OK
    DeliverySys -> WMS: 在庫引当要求
    activate WMS
    WMS -> InventoryDB: 引当可能在庫検索
    activate InventoryDB
    InventoryDB --> WMS: 在庫リスト
    WMS -> InventoryDB: 在庫引当(ロック)
    InventoryDB --> WMS: 引当完了
    deactivate InventoryDB
    WMS --> DeliverySys: 引当成功
    deactivate WMS
    
    DeliverySys -> CustomerSys: 受注確認
    DeliverySys -> Notification: 受注通知メール送信
    activate Notification
    Notification --> CustomerSys: メール配信
    deactivate Notification
    
    note over DeliverySys: ピッキング・出荷処理(省略)
    
    DeliverySys -> GPS: 配送追跡開始
    activate GPS
    loop 配送中(30秒ごと)
        GPS -> DeliverySys: 位置情報更新
        DeliverySys -> CustomerSys: 配送状況API提供
    end
    GPS --> DeliverySys: 配送完了検知
    deactivate GPS
    
    DeliverySys -> WMS: 出荷実績確定
    activate WMS
    WMS -> InventoryDB: 在庫減算・実績記録
    activate InventoryDB
    InventoryDB --> WMS: 更新完了
    deactivate InventoryDB
    WMS --> DeliverySys: 出荷確定
    deactivate WMS
    
    DeliverySys -> TaxEngine: 最終酒税計算
    activate TaxEngine
    TaxEngine --> DeliverySys: 請求額(本体+酒税)
    deactivate TaxEngine
    
    DeliverySys -> AccountingSys: 売上計上・請求データ送信
    activate AccountingSys
    AccountingSys -> AccountingSys: 請求書発行
    AccountingSys -> CustomerSys: 請求書送信(PDF)
    AccountingSys --> DeliverySys: 計上完了
    deactivate AccountingSys
    
    DeliverySys -> Notification: 納品完了通知
    activate Notification
    Notification --> CustomerSys: メール/SMS送信
    deactivate Notification
    
else 与信NG
    DeliverySys -> CustomerSys: 受注却下(与信超過)
    DeliverySys -> Notification: 却下通知
    activate Notification
    Notification --> CustomerSys: メール送信
    deactivate Notification
end

deactivate DeliverySys

@enduml
```

---

## シーケンス図の凡例

### アクター
- **入荷担当者**: 倉庫での入荷検品を行う
- **倉庫管理者**: 在庫管理・棚卸を行う
- **出荷担当者**: ピッキング・梱包を行う
- **配送員**: 配送・納品を行う
- **営業担当**: 受注・クレーム対応を行う

### システム
- **スマホアプリ**: 現場作業員用モバイルアプリ(Android/iOS)
- **配送管理システム**: Django製中核システム(配送計画・追跡・実績管理)
- **倉庫管理システム(WMS)**: 在庫・ロケーション管理
- **在庫DB**: PostgreSQL(在庫マスタ・トランザクション)
- **顧客システム**: EOS/EDI経由の受発注システム
- **GPS追跡**: リアルタイム位置情報サービス

### 主要な業務フロー
1. **入荷**: ASN受信 → 検品 → 在庫計上 → ロケーション格納
2. **保管**: 在庫監視 → 賞味期限管理 → 棚卸 → ロケーション最適化
3. **出荷**: 受注 → 引当 → ピッキング → 検品 → 配送 → 納品
4. **例外**: 緊急配送 → 返品 → クレーム対応

### 技術要素
- **バーコードスキャン**: 商品・ロケーション識別
- **トランザクション管理**: 在庫整合性保証
- **リアルタイム通信**: WebSocket/API連携
- **位置情報追跡**: GPS/Geofencing
- **酒税計算**: 法定税率適用エンジン
