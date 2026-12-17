<div align="center">
  
  # 最近1年で調べたIT関連の事

</div>
  
  ## PHPの脆弱性
　2026年の10月頃、様々なWebサービス、サイトがメンテナスに入りました。原因は**PHPに重大なセキュリティの欠陥が見つかった**という事でした。ITについて知見が深くない私にはPHPという単語だけでは何が起きているか詳しく理解する事はできませんでした。しかし、多くのWebサービスのメンテナンスや様々な報道媒体でも取り上げられていること、記者会見などを開く前にX（旧Twitter）で高市早苗首相が緊急案件として発信していることなどから、その緊急性と重要性を感じ取りました。  
 　**PHPの脆弱性**が一体どういうことなのか調べてみると、  
  
・危険度は10点満点中9.2点  
・外部から不正なプログラムを実行できてしまう  
・修正プログラムの情報流出  
・Webサイトの改ざんなどに繋がる 

という事がわかりました。  
　ITに関して知識もなく未経験、サーバーの運用などをしているわけでもない私にこの問題に対してできることは、現状ありません。しかし、この一連の問題からはエンジニアなどの業種に関わらず、速すぎる世界が変わるスピードとそこから生まれる問題に**迅速に対応できる**技術を持った人間にならなければ、仕事や職業に関わらず生きていく上で淘汰されてしまうという事を教訓として学びました。  
 ## 多様化するAI  
　昨今は**現在進行形の最盛期**と言っても過言では無いほどAIが進歩、台頭してきています。私が大学に入学した2022年頃はChatGPTの名前すら知らない人が大勢いました。しかしこの数年でChatGPTに限らず**Gemini、Copilot、Claude、Grok、DeepSeek、Kling AI、Suno AI**など多くの人が文章、音楽、映像などの生成、推論、多言語処理など多くの分野でそれぞれに特化した多種多様なAIを使いこなすようになりました。  
　最近ではMuseなどのエージェントAIなども台頭してきており、最早AIに不可能は無いのではないかと思ってしまうほどです。そこで私は急速に進化、成長する様々なAIのうち、どの分野に対して何が最適なのかを独自に調べました。
 
```mermaid
flowchart LR
    Start([やりたい作業]) --> Text[文章作成・企画・壁打ち]
    Start --> Code[プログラミング・開発]
    Start --> Search[調査・資料要約・Google連携]
    Start --> Image[画像・デザイン生成]
    Start --> Video[動画生成]
    Start --> Audio[音楽・音声生成]

    Text --> AI_Text["<b>ChatGPT</b> / <b>Claude</b><br>汎用性・自然な日本語・構成力"]
    Code --> AI_Code["<b>Claude</b> / <b>GitHub Copilot</b> / <b>Cursor</b><br>コード生成・デバッグ・エディタ統合"]
    Search --> AI_Search["<b>Gemini</b> / <b>Perplexity</b><br>最新情報検索・長文や動画の要約"]
    Image --> AI_Image["<b>Midjourney</b> / <b>Imagen</b> / <b>DALL-E</b><br>イラスト・写真風・ロゴ作成"]
    Video --> AI_Video["<b>Sora</b> / <b>Veo</b> / <b>Runway</b><br>テキストや画像からの動画生成"]
    Audio --> AI_Audio["<b>Suno</b> / <b>ElevenLabs</b><br>楽曲制作・自然なナレーション"]

    style Start fill:#f5f5f5,stroke:#333,stroke-width:2px
    style AI_Text fill:#e3f2fd,stroke:#1976d2
    style AI_Code fill:#e8f5e9,stroke:#388e3c
    style AI_Search fill:#fff3e0,stroke:#f57c00
    style AI_Image fill:#f3e5f5,stroke:#7b1fa2
    style AI_Video fill:#fce4ec,stroke:#c2185b
    style AI_Audio fill:#e0f2f1,stroke:#00796b
```
