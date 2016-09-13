### コマンド一覧
シングルプレイ時は、Op権限が無い場合やDebugMode無効時でも利用可能です

- `/eew setup` Twitter認証セットアップを開始します。すでに認証済みの場合は利用できません。
- `/eew deletesettings` Twitter認証設定ファイルを消去します。(コマンドを実行すると確認メッセージが表示されます)
**通常利用する必要はありません。**なんらかの理由により、Twitterと再認証が必要になった場合に利用して下さい。
- `/eew p2p <Raw Text>` `/eew p <Raw Text>` DebugMod有効時のみ利用可能です。
Raw Textを処理し、地震情報の受信を再現します。サーバーで実行している場合、**全てのユーザーが見える状態で送信される**ので注意して下さい。Raw Textのフォーマットは[こちらを](http://p2pquake.ddo.jp/p2pquake/EPSP/partA_010.html#base-5)ご覧ください。
- `/eew twitter <Raw Text>` `/eew t <Raw Text>` DebugMod有効時のみ利用可能です。
Raw Textを処理し、緊急地震速報の受信を再現します。サーバーで実行している場合、**全てのユーザーが見える状態で送信される**ので注意して下さい。Raw Textのフォーマットは[こちらを](http://d.hatena.ne.jp/Magi/20110403)ご覧ください。
- `/eew help` コマンドのヘルプを表示します。