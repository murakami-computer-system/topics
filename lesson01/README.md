# 第1回 ソースコードはどのように実行されるのか

## 到達目標

- ソースコードから実行までの流れを説明できる
- コンパイル型言語とインタプリタ型言語の違いを説明できる
- 実行ファイルとプロセスの違いを説明できる

---

# 事前準備

本演習では以下のWebアプリを利用する。

- Compiler Explorer
- Replit

---

# 演習1 Cプログラムの実行

## ソースコード

```c
#include <stdio.h>

int main()
{
    printf("Hello C\n");
    return 0;
}
```

## 実施手順

1. Compiler Explorer を開く
2. 上記コードを入力する
3. 生成されるアセンブリを確認する
4. 以下について記録する

- main 関数はどこにあるか
- printf 呼び出しはどのように表現されているか

---

# 演習2 Pythonプログラムの実行

## ソースコード

```python
print("Hello Python")
```

## 実施手順

1. Replitを開く
2. Pythonを選択する
3. 実行する
4. 出力結果を確認する

---

# 演習3 Javaプログラムの実行

## ソースコード

```java
public class Hello {
    public static void main(String[] args)
    {
        System.out.println("Hello Java");
    }
}
```

## 確認事項

- Javaは何によって実行されているか
- C言語との違いは何か

---

# 演習4 JavaScriptプログラムの実行

## ソースコード

```javascript
console.log("Hello JavaScript");
```

## 確認事項

- Node.jsの役割は何か
- ブラウザ上JavaScriptとの違いは何か

---

# まとめ

次の表を完成させなさい。

|言語|実行主体|
|---|---|
|C| |
|Python| |
|Java| |
|JavaScript| |

---

# 作図課題

以下のいずれかについて図を作成する。

```text
hello.c
↓
gcc
↓
実行ファイル
↓
プロセス
```

または

```text
hello.py
↓
Python Runtime
↓
プロセス
```

作成した図は

images/

に保存すること。

---

# レポート用メモ

以下について100～200字でまとめる。

- CとPythonの違い
- JavaとJavaScriptの違い
- 今日学んだこと
