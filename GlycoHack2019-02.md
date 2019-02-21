

* GlyTouCan
  * GTCC登録（青木）
    * gtcから登録してAPI_HOSTNAME=https://test.api.gtc.glycosmos.org
    * http://mylist.glycosmos.org/demo/ mylistコンポーネントに表示させる。
    * コンポーネントをGlyTouCanのプロフィールページから表示できるようにし、バッチで拡張したデータ（フォーマット認識とValidator）組込中。
  * Sparqlet開発 （新町）
    * 登録日を取得するsparqlet
    * detectformatを取得するsparqlet
  * Webcomponent開発（新町）


* WURCSvalidator
  * WURCSFrameworkのクラス作成（三浦） https://gitlab.com/glycosmos/miura-problems/issues/14
  * ブランチをmasterにマージ
  * document https://docs.google.com/document/d/1MLAa2IumueyoW2_aGWE7YSgsZpp28K3kR9daGZ10DJY/edit#heading=h.nevhu366juqg

* WURCSFramework
  * 不具合の修正（三浦）
    * 綺麗に入れ替わる問題 https://gitlab.com/glycosmos/miura-problems/issues/17 かすかな光が（笑）
    * https://gitlab.com/glycosmos/miura-problems/issues/17#note_143456878
    * 全WURCSに対するテストを実行

* Pathway repository(李）
  * User interface design
  * Design of processing step  of input data

* Glycosmos Pathway
  * viewerに表示させるUniprotIDとProteinNameの情報を取得するSparqlistを作成。viewerにUniprotID、ProteinName、glycoproteinsページへのリンクを追加。（小野）

* [GlycoPOST](https://glycopost.glycosmos.org/)（渡辺）
  * License、コンタクトフォームなどの整備
  * インターフェース改良
  * など（週末がサーバメンテナンスなので、来週更新します）
  * 4月の正式リリース後の運用について
    * サーバメンテナンス情報の共有など

* Glycosylation Pathway Viewer(赤瀬）
  * 糖鎖の合成経路のSVGファイルの解析
  * 入力されたRNAseqデータを元に、SVGファイルを書き換えるpythonスクリプトを作成
  * ひとまずローカルでAPI化中
<img src="https://user-images.githubusercontent.com/45750733/53148560-6a18a780-35ee-11e9-8c12-09eb2db20e0e.png" width="300px">

* MCAWidとUniprotのtriple作成（細田）
  * MCAWidからCFG glycan array実験で使用しているGBP(Glycan binding protein)のGenBank, Swiss Prot, PDBを取得できた。
  * MCAWidとUniprot idのtripleを作成するためにcsvファイルを作成する