@startuml
title 酒類卸配送業務 全体シーケンス図
actor 配送員 as D
participant 顧客 as C
participant "配送システム" as SYS
participant "倉庫システム" as W
participant "在庫DB" as DB

== 入荷 ==
note over D, DB: メーカーから入荷
D -> SYS: ASN受信/発注確認
SYS -> W: 入荷指示
W -> DB: 在庫更新(入庫)
DB --> W: 確認

== 保管 ==
note over W: リアルタイム在庫管理\nロット/場所管理

== 出荷 ==
C -> SYS: 注文(EOS/EDI/Web)
SYS -> W: ピッキングリスト発行
W -> D: 出荷指示/ハンディ検品
D -> W: バーコードスキャン
W -> DB: 在庫更新(出庫)
SYS -> D: 配車/運行指示
D -> C: 配送実行
D -> SYS: 配送完了報告(位置情報)
SYS -> C: 納品確認/請求

note over SYS: 酒税計算/債権チェック\nリベート管理
@enduml
