# NEZEX

最新版はY--Tamura/peg4d-javaの[nezex](https://github.com/Y--Tamura/peg4d-java/tree/nezex)ブランチ  
正規表現PEGは [/src/resource/regex.p4d](https://github.com/Y--Tamura/peg4d-java/blob/nezex/src/resource/regex.p4d) にありまぁす

実行コマンドは  
`java -jar nez-x.x.x.jar nezex -r <regexfile> -i <inputfile> -o <outputpegfile>`  
で、`-i`と`-o`は省略可能。  
regexfileは変換対象の正規表現の書かれたファイルで、inputファイルはその正規表現を用いて解析したい文字列ファイル、
outputpegfileは正規表現から変換されたPEGを書き出すファイルで、指定がなければ(./nezex.p4d)となる。

## パッケージ org.peg4d.regex 内の各クラスの簡単な解説
### index

* [RegexObjectGenerator](#OGen)  
* [RegexObject](#Obj)  
	* [RegSeq](#ObjSeq)  
	* [RegChoice](#ObjChoice)  
	* [RegCharSet](#ObjChar)  
	* [RegCharAny](#ObjCharAny)  
	* [RegCharBracket](#ObjCharBra)  
	* [RegNonTerminal](#ObjNT)  
	* [RegNull](#ObjNull)  
* [Quantifier](#Qu)  
* [RegexPegGenerator](#PGen)  

## <a name="OGen"> RegexObjectGenerator
正規表現AST(ParsingObject)からPEGAST(RegexObject)への変換をconvertメソッドで行っている。  
ParsingObjectのタグ情報を基に対応するRegexObjectのインスタンスを作っている。  

その後、piメソッドでORの展開を行い、pi2メソッドで演算子の展開を行っている。  
(sortChoiceメソッドは悪名高いORの長さ降順ソートである)　　

したがって名称が紛らわしいがcontinuationBasedConversionメソッドで行っているのは演算子のOR展開だけである。  

ちなみにpiは(a, (b, (c, `null`)))、pi2は(((`null`, a), b), c)と優先度が真逆である(考えはしたが正しいという確証はない)。  
~~また演算子の展開によってORを含むシークエンスが発生するので、適用順序は逆のほうが適正なのかもしれない(君子幸に正を賜え)。~~  
(2015/02/24 試しに適用順序を逆にして動くようにしてみた)  
変換時には後方参照に関連する非終端記号はいじらないようにしている。触らぬ神に祟りなし。  
変換を行ったRegexObjectをちぎっては(piは後ろに、pi2は前に)投げちぎっては投げを繰り返して、ちぎれなくなったら変換終了である。

バグを発見したらだいたいpiかpi2に原因があると思って大丈夫なくらい、ここが処理の本丸であり最強のスパゲティである。  

作られたPEGルールたちは`Map<String, RegexObject> rules`に格納される。  

##<a name="Obj"> RegexObject
以下に示す具体的な正規表現AST用クラスたちの抽象クラスである。  

後述する[Quantifier](#Qu)のほか、後方参照の対象になっているか否かを示す`boolean look`、
行頭一致(未対応)であるか否かを示す`boolean beginWith`、行末一致(未対応)であるか否かを示す`boolean endWith`、
否定であるか否かを示す`boolean not`(否定ならtrueである)などの値を持つ。  

`boolean writePegMode`は`toString()`時に`boolean look`がtrueならば`<def T e>`や`<isa T>`のようにするか否かのフラグである。(setWriteModeメソッドで一括変更できる)　　

toStringで出てくるのはPEGルールであり、中身の文字列ではない。  
抽象メソッドgetLetterはtoStringと違い、非終端記号から終端記号まで辿って実際の文字列を取ってくる(ようがんばっている)。

### <a name="ObjSeq"> RegSeq
### <a name="ObjChoice"> RegChoice
両者はPEGASTの構造のキモである。RegSeqが e1 e2 ...、RegChoiceが e1 / e2 /...といった感じ。 　　

基本的にRegCharSet以下のオブジェクトはRegSeqかRegChoiceの`list <RegexObject>`内に存在する。  
もちろんRegSeqかRegChoiceの`list <RegexObject>`にRegSeqかRegChoiceが入ることもある。

### <a name="ObjChar"> RegCharSet
文字列(PEGでいうところの'a')である。また下記[RegCharAny](#ObjCharAny)・[RegCharBracket](#ObjCharBra)の継承元にもなっている。  
setに一文字ずつ格納していくのがこれと下記２クラスの共通事項。
ちなみに現状の実装では文字列といっても(RegCharSetに限っては)一文字ずつしか格納されない(はずだ)が、もちろん複数文字の入力にも対応している。  

ちなみにコメントアウトされているunicodeToStrメソッドには、正規表現で`\u00B5`のように指定されたユニコード文字を
直接PEGに埋め込んだらどうなるのだろうかという過激な思想の元とりあえず作ったものの、さすがに採用を見送ったという経緯がある。

### <a name="ObjCharAny"> RegCharAny
ワイルドカード('.')専用のクラスである。それだけ。

### <a name="ObjCharBra"> RegCharBracket
正規表現における`[abc]`とか`[[:ascii:]]`用のクラスである。  
addClassCharメソッドにて各クラスに対応する文字列をベタに埋め込む涙ぐましい処理を行っている。
さすがにUnicodeに存在する膨大なクラスへの対応は見送った。許して。([/src/resource/regex.p4d](https://github.com/Y--Tamura/peg4d-java/blob/nezex/src/resource/regex.p4d)の最下部参照)  

getLetterの実装はかなり怪しい。  
toStringで格納された文字をすべて'/'で区切る形で表示するようしてあるが、ここまで作ってPEGにも`[abc]`みたいな書き方が
存在するんじゃね？ と気付いて後のfestival開催中。

## <a name="ObjNT"> RegNonTerminal
非終端記号用クラス。後方参照の対象となっているなら`boolean refer`がtrueになり、後方参照をしたいのなら`boolean isa`が
trueになる。  
ちなみにRegNonTerminalの持つ`RegexObject child`に非終端記号の参照先が書かれ、
逆に参照先の`RegexObject parent`に参照元の非終端記号が書かれるので相互参照が可能である。  

toStringでしつこくwritePegModeやらisaやらdefを参照しているのは、無駄な`<def T e>`や`<isa T>`をいたずらに作成して
動作を激重にしないため。

## <a name="ObjNull"> RegNull
ぬるぽで落ちるのが気に食わないので、いっそNullObjectを作ってしまおうと開き直った結果。反省はしていない。　　

一応無駄にRegNullをRegSeqやRegChoiceにadd/pushしないようにはしている(RegexObjectの当該メソッド参照)。

## <a name="Qu"> Quantifier
演算子用クラス。正規表現には具体的な回数指定も存在するので、それにも対応している。  
repeatRuleは回数指定に対応してその回数トークンを繰り返して'/'でくくるという豪快な実装だが、これしか解決策が思い浮かばなかった。  

正規表現の最短一致演算子(+?,*?,??)がtoStringされるときは最後の(?)を削って表示するという豪快なことをしているが、
continuation-based conversionで適切な形に変換されている(と信じている)ので大丈夫(なはず)である。  

(ちなみに最小値がゼロである場合の表示がうまくいっていない気がする。)

## <a name="PGen"> RegexPegGenerator
生成されたルールたちを受け取ってPEGソースを吐き出す最終工程。  
現状の実装では、文章から正規表現に一致するすべての部分をMatchedオブジェクトとして取り出せる仕様になっているので、
完全一致のみの結果が欲しいのであれば要仕様変更。  
`Toplevel = _ Match _`とかでなんとかなるはず。

- - -

Thank you for your reading.  
2015/2/23 とりあえず執筆  

- - -