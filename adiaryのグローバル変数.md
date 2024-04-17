adiaryでは基本的に全部グローバル変数に突っ込むことで高速化を実現している。一々ライブラリのファイル見に行ったり、関数や変数のアロケートしてると時間掛かるからだと思う。

コードリーディングした結果を書いているので、内容は正しくない場合がある

## 基底階層

| 変数名          | 内容                       | 値の例        | 備考                                                                                                                                   |
| --------------- | -------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ROBJ            | ルートオブジェクト         | Satsuki::Base |                                                                                                                                        |
| DB              | DB                         | ハッシュ      |                                                                                                                                        |
| VERSION         | adiaryのバージョン         | `3.50`        |                                                                                                                                        |
| OUTVERSION      | 表示用のバージョン         | `'3.50n'`     |                                                                                                                                        |
| EXTENDS_VERSION | adiary-extendsのバージョン | `'0.1.0'`     |                                                                                                                                        |
| now             | 現在日時                   | ハッシュ      | `year`, `mon`, `day`, `hour`, `min`, `sec`が入っており、`mon`と`day`はゼロパディングされている。`_mon`, `_day`にパディングなしがある。 |
| sphone          | スマホ判別                 | 真偽値        | UAにAndroid, iPhone, iPadのいずれかの文字列があるかどうかを見ている                                                                    |

## ROBJ

ルートオブジェクト

| 変数名       | 内容                        | 値の例                                        | 備考                         |
| ------------ | --------------------------- | --------------------------------------------- | ---------------------------- |
| Timer        | タイマー                    | Satsuki::Timer                                | 処理時間計測用と思われる     |
| VERSION      | 基底階層の内容と同じ        |                                               |                              |
| ENV          | 環境変数？                  |                                               |                              |
| INC          | includeされているファイル？ |                                               | オートローダー関係と思われる |
| ARGV         | コマンドライン引数          |                                               | `@ARGV`                      |
| UID          | そのまんま                  |                                               | `$<`                         |
| GID          | そのまんま                  |                                               | `$(`                         |
| PID          | そのまんま                  |                                               | `$$`                         |
| CMD          | そのまんま                  |                                               | `$0`                         |
| STDIN        | そのまんま                  |                                               | `*STDIN`                     |
| IsWindows    | そのまんま                  | 真偽値                                        | `$^O eq 'MSWin32'`           |
| Status       | HTTP status code            |                                               |                              |
| LoadpmCache  |                             |                                               |                              |
| FinishObjs   |                             |                                               |                              |
| CGI_mode     |                             | `'CGI-Perl'`                                  |                              |
| Content_type |                             | `'text/html'`                                 |                              |
| Headers      | レスポンスヘッダ            |                                               |                              |
| SystemCode   | 文字コード                  | `'UTF-8'`                                     |                              |
| CodeLIB      |                             |                                               |                              |
| Locale       |                             |                                               |                              |
| TM           | 現在日時                    |                                               | `time`                       |
| WDAY_name    |                             | `['Sun','Mon','Tue','Wed','Thu','Fri','Sat']` |                              |
| AMPM_name    |                             | `['AM','PM','AM']`                            |                              |
| SkeletonExt  |                             |                                               |                              |
| JumpCount    |                             |                                               |                              |
| NestCount    |                             |                                               |                              |
| CurrentNest  |                             |                                               |                              |
| MaxNest      |                             |                                               |                              |
| SkelDirs     |                             |                                               |                              |
| Error        |                             |                                               |                              |
| Debug        |                             |                                               |                              |
| Warning      |                             |                                               |                              |
| Message      |                             |                                               |                              |
|              |                             |                                               |                              |
|              |                             |                                               |                              |
|              |                             |                                               |                              |
|              |                             |                                               |                              |

## ENV

環境変数

| 変数名          | 内容                   | 値の例 | 備考 |
| --------------- | ---------------------- | ------ | ---- |
| SatsukiTimer    | さつきタイマーを使うか | 真偽値 |      |
| SatsukiExit     |                        | 真偽値 |      |
| SatsukiCacheDir |                        |        |      |
| Cookie_path     |                        |        |      |
| Develop         |                        |        |      |
| DevelopJS       |                        |        |      |
| ENV_print       |                        |        |      |
| No_redirect     |                        |        |      |
| DESTROY_debug   |                        |        |      |
| CompilerLog     |                        |        |      |

## その他

## 記事関係

| 変数名    | 内容          | 値の例           | 備考 |
| --------- | ------------- | ---------------- | ---- |
| yyyymmdd  | 投稿日時      | `20190223`       |      |
| update_tm | 更新日時      | `1706364949`     |      |
| link_key  | 記事URLのやつ | `02`             |      |
| name      | 投稿者        | `Lycolia Rizzim` |      |
| text      | 記事本文      |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
|           |               |                  |      |
