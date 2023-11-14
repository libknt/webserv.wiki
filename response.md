# responseクラスの概要

responseクラスはrequestクラスからリクエストの情報を受け取って、メソッドやバージョン、リクエストパスなどの妥当性を確認し、適切なレスポンスを返すために必要な情報を保有する。

## responseクラスのメンバ

- status code リクエストの妥当性に応じた、ステータスコードをenumで管理する。(200 OK, 404 NOT FOUNDなど)

- header レスポンスを返すのに必要なヘッダーを用意して、連想配列(map)で管理する。今回対応するヘッダーは以下の通り。
-- content-length
-- content-type

- body レスポンスで返すボディーの内容をstringで管理する。

これらの情報を最終的にresponseのメンバ関数を用いて、1つのstringとしてsendするようにする。


