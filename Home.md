<img src="https://github.com/user-attachments/assets/ab7c0fcd-b786-4672-9856-51ef4b415554" width="500">

## 🧠as-macroとは？
as-macroは、高級言語の構文を備えた、シンプルだが強力な高級アセンブラです。

* 🧩ELFオブジェクトファイルを直接生成
* ⚙️C言語より大幅に低い抽象化
* ⏳C言語との高い互換性
* 💡アセンブラとリンカのセルフホストを目指す

```
　低　　Python
　｜
　｜　　Rust
抽象度　C
　｜
　｜　　as-macro
　低　　機械語　アセンブラ
```
as-macroはx64アセンブラを使いこなし、x64機械語について**バイナリレベルで理解している人**をユーザーとして想定しています。

## 📚このWikiについて
このWikiでは、次のような情報をまとめます:
* [[言語の概要]] : 構文・設計思想・仕組み
* [[チュートリアル]] : Hello, World!と機械語
* [[文法]] : 関数定義、マクロ、型システム
* [[ベストプラクティス]] : as-macroのコードを書くときに、心がけるべきことがら
* [[標準モジュール]] : coreとstdについて
* [[C言語との連携]] : C言語との関数や型の対応について
* [[ツール]] : シンタックスハイライトなどのツールについて
* [[FAQ]]

## 🧑‍💻サンプルコード
```
import std;

static string: [char; 20] = "Hello, World!\n";

pub fn main() {
    let fd: i64@rdi;
    let msg: *char@rsi;
    let len: i64@rdx;

    fd = stdout;
    lea(msg, string[0]);
    len = 14;

    write(fd, msg, len);
};
```

## 🔍MIPSアセンブラのASMACROとの関連性
MIPSアセンブラのASMACROとは、
```
asmacro LOAD_CONST, reg, val
    li \reg, \val
endasm
```
みたいにしてマクロを定義できる機能です。(by ChatGPT、未検証)

asmacroで検索をかけたところ、たまたま見つけたものです。似たような機能で偶然似たような名前ですが、全く無関係です。