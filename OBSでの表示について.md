## シーンコレクションのインポート
ダウンロードいただいたファイルの中に、テンプレートとなるOBSのシーンコレクションファイルがあります。  
OBSのメニューの`シーンコレクション` -> `インポート`よりdispchangeplayerplugin.jsonファイルをインポートしてください。  
![obs_1](https://raw.githubusercontent.com/RLNoNaMe/DispChangePlayerPlugin/master/wiki_img/obs_1.png)

## シーンコレクションの初期設定
`bakkesmod`フォルダ->`data`フォルダ->`dispchangeplayer`フォルダ内に、  
勝利チーム、交代選手がテキストファイルで出力されます。  
インポートしたシーンのテキストを右クリックし、プロパティから`ファイルからの読み取り`にチェックを入れ、  
出力されたテキストファイルを下記のように設定してください。  
**※テキストファイルは試合後に出力されるため、`dispchangeplayer`フォルダ、テキストファイルがない場合は適当に1試合終えてください。**

|ソース|テキストファイル|
|:----|:---|
|plugin_bg|背景です。|
|winner|win_team_orange.txt, win_team_blue.txt|
|change_player|random_change_player_name.txt|
|win_team_blue|win_team_blue.txt|
|win_team_orange|win_team_orange.txt|
|random_change_player_name|random_change_player_name.txt|
|random_change_player_name_on_team_blue|random_chagen_player_name_on_team_blue.txt|
|random_change_player_name_on_team_orange|random_chagen_player_name_on_team_orange.txt|
|rank_change_player_name_on_team_blue|rank_chagen_player_name_on_team_blue.txt|
|rank_change_player_name_on_team_orange|rank_chagen_player_name_on_team_blue.txt|
|change_low_score_player_name|change_low_score_player_name_on_lose_team.txt|

![obs_2](https://raw.githubusercontent.com/RLNoNaMe/DispChangePlayerPlugin/master/wiki_img/obs_2.png)

## シーンの操作について
ソースの目玉アイコンをクリックすることで、交代選手の表示を切り替えることができます。
![obs_3](https://raw.githubusercontent.com/RLNoNaMe/DispChangePlayerPlugin/master/wiki_img/obs_3.png)

[→6. よくある質問に進む](https://github.com/RLNoNaMe/DispChangePlayerPlugin/wiki/よくある質問)