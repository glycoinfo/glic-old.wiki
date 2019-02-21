# GlyTouCan
  * GTCC登録（青木）
    * gtcから登録してAPI_HOSTNAME=https://test.api.gtc.glycosmos.org
    * http://mylist.glycosmos.org/demo/ mylistコンポーネントに表示させる。
    * コンポーネントをGlyTouCanのプロフィールページから表示できるようにし、バッチで拡張したデータ（フォーマット認識とValidator）組込中。
  * Sparqlet開発 （新町）
    * 登録日を取得するsparqlet
    * detectformatを取得するsparqlet
  * Webcomponent開発（新町）


# WURCSValidator
  * WURCSFrameworkのクラス作成（三浦） https://gitlab.com/glycosmos/miura-problems/issues/14
  * ブランチをmasterにマージ
  * document https://docs.google.com/document/d/1MLAa2IumueyoW2_aGWE7YSgsZpp28K3kR9daGZ10DJY/edit#heading=h.nevhu366juqg

# WURCSFramework
  * 不具合の修正（三浦）
    * 綺麗に入れ替わる問題 https://gitlab.com/glycosmos/miura-problems/issues/17 かすかな光が（笑）
    * https://gitlab.com/glycosmos/miura-problems/issues/17#note_143456878
    * 全WURCSに対するテストを実行

# Pathway repository(李）
  * User interface design
  * Design of processing step  of input data

# Glycosmos Pathway
  * viewerに表示させるUniprotIDとProteinNameの情報を取得するSparqlistを作成。viewerにUniprotID、ProteinName、glycoproteinsページへのリンクを追加。（小野）

# [GlycoPOST](https://glycopost.glycosmos.org/)（渡辺）
  * License、コンタクトフォームなどの整備
  * インターフェース改良
  * など（週末がサーバメンテナンスなので、来週更新します）
  * 4月の正式リリース後の運用について
    * サーバメンテナンス情報の共有など

# Glycosylation Pathway Viewer(赤瀬）
  * 糖鎖の合成経路のSVGファイルの解析
  * 入力されたRNAseqデータを元に、SVGファイルを書き換えるpythonスクリプトを作成
  * ひとまずローカルでAPI化中
<img src="https://user-images.githubusercontent.com/45750733/53148560-6a18a780-35ee-11e9-8c12-09eb2db20e0e.png" width="300px">

# MCAWidとUniprotのtriple作成（細田）
  * MCAWidからCFG glycan array実験で使用しているGBP(Glycan binding protein)のGenBank, Swiss Prot, PDBを取得できた。
  * MCAWidとUniprot idのtripleを作成するためにcsvファイルを作成する


# 論文関係
  * GlycoCoO - GlycoNAVI, GlyConnect, UniCarbKBのＲＤＦから他にないデータを取得するSPARQL Queryの検討（山田）
    * それぞれ作成されたRDFデータ自体に問題が含まれるため、調査しながら検討中
  * TIGG 総説 - "糖鎖の名前、GlycoCT, WURCS, IUPAC, ...表記法、SNFGなどの記号表記などについて"　をまとめている。（山田）
 
# 書類作成⇒送付
  * 2019 日本糖質学会ワークショップ公募（木下、山田）
  * wwPDB Carbohydrate Remediation 2019（山田）

# GlyCosmosリソースアイコン　（木下、山田、細田、小野、安形）

# GlyCosmosとGlycoNAVIの連携（山田、（塩田））
  * glycosmos-railsを説明して頂き、必要なところの修正ができるようになった。（山田）

# 展示ブース検討
  * 第78回日本癌学会学術総会 企業展示　資料依頼（山田）
