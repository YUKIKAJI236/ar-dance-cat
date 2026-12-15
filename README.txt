日本ポスター AR 動画自動再生版

1. ZIPを展開し、index.html、target.jpg、video.mp4を同じHTTPS公開フォルダに配置します。PCでの開発時は localhost も利用可能です。
2. スマートフォンのSafari/Chromeで公開URLを開き、カメラ起動を押します。初回は画像認識データのブラウザ内生成を試みます。
3. target.jpg のポスター全体をカメラに映すと、動画がミュートで自動再生される設計です。

推奨：事前に targets.mind を作成すると端末での生成が不要になります。
https://hiukim.github.io/mind-ar-js-doc/tools/compile/
上記で target.jpg を選択し、Start、Download の順で操作し、生成した targets.mind を同じフォルダに置きます。古い名刺用 targets.mind は使用しないでください。

注意：外部CDNに接続できない実行環境のため、事前生成済みの .mind は同梱していません。自動変換・AR・カメラの実機動作は未検証です。ブラウザ内変換が失敗する場合は公式コンパイラで事前生成してください。動画は元の添付ファイルです。
