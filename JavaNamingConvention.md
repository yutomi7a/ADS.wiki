
Javaの命名規則(九州テクノカレッジ版)
------
**識別子**(クラスやメソッドの名前のこと)を命名する規則について解説します。

[Google](https://kazurof.github.io/GoogleJavaStyle-ja)や[Sun](http://web.archive.org/web/20080206164957/http://www.tcct.zaq.ne.jp/ayato/programming/java/codeconv_jp/index.html)などが提案した規則を参考にしています。命名規則は企業や開発チームごとに異なる場合があるので、なるべくその場その場でそれらに従うようにしましょう。
## 1 すべての識別子への共通ルール 

**半角英数字(ASCII文字か数字)のみ**を使います。また後述するいくつかの場合ではアンダースコアも使います。多くの場合、英単語またはその組み合わせを、以下で解説する**大文字キャメルケース**(UpperCamelCase)、**小文字キャメルケース**(lowerCamelCase)、ないし全て小文字で書くことになります。

<!-- 本命名規則では、 `name_` 、 `mName` 、 `s_name` や `kName`
といったような特別な接尾辞や接頭辞は**使いません**。 -->
### 1.1 キャメルケースの定義

\"IPv6\"や、\"iOS\"のような頭字語や見慣れない形があるように、フレーズをキャメルケースに書き換える方法はいくつもあります。このスタイルでは以下のような手順を定めることにします。

名前の通常の形から始めて、

1.  言葉を素のASCIIに変換し、アポストロフィを除去します。例えば、\"Müller's
    algorithm\" は "Muellers algorithm"に変換されます。
2.  これをスペースや残っている句読点（大抵はハイフン）で分離し、単語に分割します。
    -   推奨：もしもある単語が通常の利用において既に慣習的にキャメルケースの形をとっているならば、それも分解します。（例：「AdWords」
        を 「ad
        words」にする。）「iOS」のような単語そのものは真にキャメルケースになっておらず、どんな規約にも当てはまらないのでこの推奨も適用されないないことに注意すること。
3.  （頭字語を含めて）すべてを小文字にします。そして以下の語の最初の文字を大文字にします。
    -   それぞれの単語。この場合大文字キャメルケースとなります。
    -   最初の単語を除いたそれぞれの単語。この場合小文字キャメルケースになります。
4.  最後に、すべての単語を１個の識別子として連結します。

元々の単語の大文字小文字はほとんど全て無視されます。例えば、
| 元々の形  | 正しい変換例    | 誤った変換例 |
|:---|:---|:---|
|"XML HTTP request" |XmlHttpRequest    |XMLHTTPRequest |
|“new customer ID”  |newCustomerId |newCustomerID |

[2](#fnr2) やってよいが推奨されない。

> **注釈：**
> いくつかの単語は英語として曖昧にハイフン付けされています。例えば、\"nonempty\"
> と "non-empty" はどちらも正しいです。それゆえ同様に `checkNonempty` と
> `checkNonEmpty` というメソッド名はどちらも正しいです。


## 2 識別子の種類ごとのルール 

### 2.1 パッケージ名

すべて小文字で、連続する単語をそのまま繋げます。アンダースコアは使いません。例えば `com.example.deepspace` であって、 `com.example.deepSpace` や
`com.example.deep_space` は使いません。

例:
```Java
package lecture;
package com.apple.iphone.v12;
package jp.ac.kyutec;
```
### 2.2 クラス名(インターフェース名)

大文字キャメルケース(UpperCamelCase)で命名します。
一つの単語で構成される場合、1番目の文字だけ大文字にします。
複数の単語で構成される場合は、2つ目以降の単語も大文字で始めます。

例:
```Java
class Raster;
class ImageSprite; 
```

クラス名は大抵名詞か名詞句です。例えば、 `Character` や、
`ImmutableList` です。冠詞はつけません。しかし、場合によっては形容詞や形容詞句になります。（例えば、 `Readable` です。）クラス名は、シンプルで記述しやすいものにするように心掛けます。

インターフェースもクラスと同様に命名します。インターフェース名もたいていは名詞か名詞句です。（例えば `List` です。）
インターフェースであることを明示するため、小文字のiを接頭辞に用いても構いません。（例えば `iList` です。）

例:
```Java
interface RasterDelegate;
interface Storing; 
interface iFlying; 
```

### 2.3 メソッド名

小文字キャメルケース(lowerCamelCase)で命名されます。複数の単語で構成される場合、2つ目以降の単語は大文字で始めます。

例:
```Java
class Car{ // 車のクラス
  double speed = 50;  // スピード
  static int runFast(){
    this.speed *= 2;
  }
}
```

メソッド名はたいてい動詞か動詞句です。例えば、 `sendMessage` や `stop` です。

### 2.4 定数名

コンスタントケース(CONSTANT\_CASE)で命名します。すべて大文字で、各単語を１個のアンダースコアで区切ります。

例：
```Java
// 定数である
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
static final ImmutableMap<String, Integer> AGES = ImmutableMap.of("Ed", 35, "Ann", 32);
static final Joiner COMMA_JOINER = Joiner.on(',');  // Joiner は不変であるので。
static final SomeMutableType[] EMPTY_ARRAY = {};
enum SomeEnum { ENUM_CONSTANT }

// 定数でない
static String nonFinal = "non-final";
final String nonStatic = "non-static";
static final Set<String> mutableCollection = new HashSet<String>();
static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
static final ImmutableMap<String, SomeMutableType> mutableValues =
    ImmutableMap.of("Ed", mutableInstance, "Ann", mutableInstance2);
static final Logger logger = Logger.getLogger(MyClass.getName());
static final String[] nonEmptyArray = {"these", "can", "change"};
```
これらの名前は大抵名詞か名詞句です。

### 2.5 定数でないフィールド名

（staticであってもなくても）小文字キャメルケース(lowerCamelCase)で命名されます。

定数でないフィールド名の名前は大抵名詞か名詞句です。例えば `computedValues` や `index`
です。


### 2.6 ローカル変数名

小文字キャメルケース(lowerCamelCase)で命名されます。

例:

```Java
int i;
char c;
float myWidth;
```

ローカル変数名は `final` で不変であってもローカル変数は定数とは見なされないので定数として命名されるのは避けるべきでしょう。

### 2.7 型変数名

以下の２つのやり方のうちいずれかで命名されます。

-   一つの大文字アルファベット。それに１個の数字が続いて良い。例：
    `E, T, X, T2`
-   クラスの命名（5.2.2節 [クラス名](#s5-2-2-class-names)
    ）の後ろに、大文字Tを付加する。例： `RequestT, FooBarT`

## 参照文献

[Java言語の命名指針](https://qiita.com/rkonno/items/1b30daf83854fecbb814)

[プログラミングでよく使う英単語のまとめ【随時更新】](https://qiita.com/Ted-HM/items/7dde25dcffae4cdc7923#%E6%B1%82%E3%82%81%E3%82%8B%E3%81%AA%E5%91%BD%E3%81%98%E3%82%88tda-tell-dont-ask)