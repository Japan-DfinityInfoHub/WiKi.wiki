Motokoは[[DFINITY Foundation]]によって開発されたプログラミング言語である．コードは[[Internet Computer]]上で動作する[[WebAssembly]]にコンパイルされる．

> * [概要](#概要)
> * [言語の特徴](#言語の特徴)
> * 
> * 

# 概要

[[Internet Computer]]のコントラクトである[[Canister]]は，[[Actor Model]]のActorの一つとして動作し，Motokoはこの[[Actor Model]]を作成・使用するために設計されている．各アクターはオブジェクト指向で言うところのオブジェクトに相当し，１つのアクターが１つのキャニスターに対応する．Motokoでは，`async,wait`を用いた非同期の呼び出しでキャニスターを連携させることができるが，**キャニスター同士の呼び出しはAtomic性は保証されておらず注意**が必要となる．また，キャニスター( ≒ アクター)は１つのWebAssemblyインスタンスと対応しており，メモリはWASM内部の`Heap Memory`(4GiB)と外部の`Stable Memory`(8GiB)の２つに分けられている．`Heap Memory`はノードによって[[直行永続性]]が保たれるため，変数の明示的な保存は必要ないが，キャニスターのアップグレード時には`Stable Memory`に記録されているデータのみ引き継がれる．そのため，`Heap Memory`をフラッシュメモリ，`Stable Memory`をストレージとしても考えることができる．Motokoでは変数宣言時に`stable`修飾子をつけることで`Stable Memory`を使用することができるが，高階関数([[HashMap]]など)は，システム関数である[[Upgrade Methods]]を使用して`Stable Memory`に入れる必要がある．

Motokoの文法はオブジェクト指向ベースの言語に近く，ポリモーフィズムはオブジェクト型を使った[[Sub Typing]]を採用している．


# 言語の特徴

## Actorモデル



