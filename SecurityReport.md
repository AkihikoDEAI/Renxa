---
toc:
    depth_from: 1
    depth_to: 3
    ordered: false
---
<!-- ヘッダー -->
<div style="text-align: right; font-size: 12px;">脆弱性診断報告</div>
<div style="text-align: left;">Renxa株式会社様</div><br>
<div style="text-align: right;">株式会社ＪＦＲ<br>出合&emsp;章彦(Akihiko DEAI)<br>
</div>
[TOC]


<div style="page-break-before:always"></div>

# 本番環境のシステム構成
現在のシステム構成について確認したところ、以下のセキュリティ上の懸念点が見受けられました。

## 現状の問題点
### WAF(Web Application Firewall)
> Webアプリケーションに対するWAFが導入されていない

### DB構築先
> EC2インスタンス内にMySQLを直接構築・運用している

これらは一般的なセキュリティベストプラクティスと比較した場合、外部からの攻撃リスクを高める可能性があります。

## 想定されるリスク
> SQLインジェクションや不正リクエストを直接アプリケーションで受けてしまう
> OSやMySQLの脆弱性を突かれた場合、データベースが直接侵害される可能性がある
> 侵入時の影響範囲がEC2全体に及ぶ(横展開・データ漏洩リスク)

## 影響
> 顧客情報・個人情報漏洩のリスク
> サービス停止や信用低下
> インシデント対応コストの増大

# 各サービスの調査結果
1. Smart Subscribe2

1. Global Support Desk/Global Support Desk Plus

