**十分な検証はまだ出来ていないので，個人のメモ程度にご参照ください**


Motokoは[[DFINITY Foundation]]によって開発されたプログラミング言語である．コードは[[Internet Computer]]上で動作する[[WebAssembly]]にコンパイルされる．

> * [概要](#概要)
> * [言語の特徴](#言語の特徴)
>     * [Actorモデル](#Actorモデル)
> * 

# 概要

[[Internet Computer]]のコントラクトである[[Canister]]は，[[Actor Model]]のActorの一つとして動作し，Motokoはこの[[Actor Model]]を作成・使用するために設計されている．各アクターはオブジェクト指向で言うところのオブジェクトに相当し，１つのアクターが１つのキャニスターに対応する．
Motokoでは，`async,wait`を用いた非同期の呼び出しでキャニスターを連携させることができるが，**キャニスター同士の呼び出しはAtomic性は保証されておらず注意**が必要となる．


キャニスター( ≒ アクター)は１つのWebAssemblyインスタンスと対応しており，メモリはWASM内部の`Heap Memory`(4GiB)と外部の`Stable Memory`(8GiB)の２つに分けられている．`Heap Memory`はノードによって[[直行永続性]]が保たれるため，変数の明示的な保存は必要ないが，キャニスターのアップグレード時には`Stable Memory`に記録されているデータのみ引き継がれる．そのため，`Heap Memory`をフラッシュメモリ，`Stable Memory`をストレージとしても考えることができる．<br><br>Motokoでは変数宣言時に`stable`修飾子をつけることで`Stable Memory`を使用することができるが，高階関数([[HashMap]]など)は，システム関数である[[Upgrade Methods]]を使用して`Stable Memory`に入れる必要がある．

Motokoの文法はオブジェクト指向ベースの言語に近く，ポリモーフィズムはオブジェクト型を使った[[Sub Typing]]を採用している．


# 言語の特徴

## Actorモデル
Motokoが他の言語と大きく異なる点として，InternetComputerにデプロイされたキャニスターを管理するActorモデルをベースに設計されている点にある．それ以外の要素は他の言語to
大差ないため，まずはActorモデルの特徴を理解することで全体を把握していきたい．



アクターは変数とメソッドを含むオブジェクトの一つである．各アクターはカプセル化されており，[[mutable variables]] (可変変数)を共有せず，非同期のメッセージングによってのみ互いのpublic関数を呼び出すことのできる．呼び出しは非同期で行われるため，JavaScriptの`async,await,promise`に近い構文を使用する．なお，Motokoでは`promise`を`future`と名付けている．



### 呼び出しの4パターン


アクターはオブジェクトとクラスの2種類の方法で定義することができ，クラスはコンストラクターからインスタンスを生成してから使用する．


actor object
```rust
actor Hello {
    public func greet(name : Text) : async Text {
        return "Hello, " # name # "!";
    };
};
``` 


actor class
```rust
actor class Hello() {
    public func greet(name : Text) : async Text {
        return "Hello, " # name # "!";
    };
};
``` 

呼び出しは次の４つに分けることができ，キャニスター( ≒ アクター)をデプロイした人・定義の2パターンずつの組み合わせとなる．**→要検証**
> * 自身のdfx.jsonからactor objectをモジュールとして呼び出し．
> * 自身のdfx.jsonからactor classをモジュールとしてimportし，インスタンス化してから呼び出し．
> * 他者がdeployしたキャニスターの[[Principal ID]]を指定して呼び出し．
> * 他者がdeployしたアクターactor classの[[Principal ID]]を指定し，インスタンス化してから呼び出し


※このうち，三番目のみcycleは相手持ちとなる．


### モジュールから呼び出し
編集中
### Principal IDから呼び出し
編集中



# 文法
## 変数

### Immutable and Mutable Variables




# メモ
actor修飾子，オブジェクトの違い，メッセージング，呼び出し，インスタンス，インポート，プリンシパルIDによる呼び出し，そのほか呼び出しパターン. 
メッセージはアクター内のキューにプッシュされ順次実行される．  shared修飾子
