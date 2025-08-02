do-try-catchを使って、エラーハンドリングを明確に書くことができます。

## 使い方
```
let flag: bool@auto;
let error: u32@auto = 0;

do(flag.eq(error, 0)) {// 変数errorが0であるとき、エラーが発生していないとする
    println!("Hello, Do!");
    try error = 1;// error occur
    println!("unreachable");
}catch {
    println!("Hello, Catch!");
    print("error code: ");
    printfln(error);
};
```

結果:
```
Hello, Do!
Hello, Catch!
error code: 1
```

`try`の実行時に、`do(...)`に渡した条件式が`false`である場合、処理を中断して`catch`節を実行します。`catch`は省略可能です。

`try`はこの位置で条件判定を行うことを表し、`do(...)`の条件が失敗（`false`）であるかによってのみ、エラーを判定します。

他言語のtry-catch構文とは違い、オーバーヘッドがほとんどないことが特徴です。