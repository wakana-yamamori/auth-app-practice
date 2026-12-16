# auth-app-practice

## 概要

COACHTECH 教材 Tutorial 10-1「認証機能 ハンズオン演習」で作成した成果物です。

- ユーザー登録・ログイン・ログアウト機能
- ログイン済みユーザーのみが閲覧できるダッシュボード画面を実装したWebアプリです。

## 使用技術

- PHP 8.x
- Laravel 10.x
- Laravel Fortify（認証）
- MySQL
- Docker/Laravel Sail

## 学んだこと

- authミドルウェアを使ってルートを保護する方法
- RouteServiceProviderとconfig/fortify.phpを連携させてログイン後のリダイレクト先を制御

## 動作確認

1. Docker Desktopを起動する
2. ./vendor/bin/sail up -dでコンテナを起動する
3. http://localhost/registerにアクセスして、新規登録する
4. 登録完了後、/dashboardに自動遷移しユーザー名・メールアドレス・登録日が表示されるのを確認する
5. 「ログアウト」ボタンを押してトップページに戻り、ログインしていない状態で/dashboardにアクセスすると、/loginへリダイレクトされることを確認する

## スクリーンショット

<img width="1470" height="956" alt="スクリーンショット 2026-12-15 22 04 17" src="https://github.com/user-attachments/assets/fd37b05e-2175-45ae-91dd-824005ff9501" />
<img width="1470" height="956" alt="スクリーンショット 2026-12-15 22 14 59" src="https://github.com/user-attachments/assets/1530181f-849c-4678-b580-0ee7a567a189" />
<img width="1470" height="956" alt="スクリーンショット 2026-12-16 22 24 08" src="https://github.com/user-attachments/assets/ec8fae2a-24f3-4576-94a9-c20b4734ac85" />
