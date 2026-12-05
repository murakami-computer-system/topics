# 第1回 ソースコードはどのように実行されるのか

## 学習目標

本演習では、以下を理解することを目標とします。

- ソースコードがどのように実行されるか説明できる
- コンパイル型言語とインタプリタ型言語の違いを説明できる
- C、Python、Java、JavaScriptの実行方法の違いを説明できる
- 実行ファイルと実行中のプログラム（プロセス）の違いを説明できる

---

# はじめに

普段私たちは次のようなプログラムを書いています。

C言語

```c
printf("Hello");
```

Python

```python
print("Hello")
```

Java

```java
System.out.println("Hello");
```

JavaScript

```javascript
console.log("Hello");
```

これらは見た目も実行方法も異なります。

しかし、

```text
ソースコード
↓
何らかの変換
↓
実行
```

という共通した流れがあります。

本演習では、この流れを観察します。

---

# 使用するWebアプリ

本演習では Compiler Explorer を使用します。

URL

https://godbolt.org/

Compiler Explorer はプログラムをコンパイルし、その結果生成されるアセンブリ言語を表示するWebアプリです。

インストールは不要です。

Webブラウザのみで利用できます。

推奨ブラウザ

- Microsoft Edge
- Google Chrome

---

# 演習1 Cプログラムを実行してみる

## Step 1

以下のURLへアクセスする。

https://godbolt.org/

---

## Step 2

画面左側のコード入力欄に次のコードを入力する。

```c
#include <stdio.h>

int main()
{
    printf("Hello C\n");
    return 0;
}
```

---

## Step 3

右側に表示される文字列を確認する。

例

```asm
main:
    push rbp
    mov rbp, rsp
```

この文字列をアセンブリ言語という。

アセンブリ言語はCPUが理解できる命令に近い表現である。

---

## Step 4

次の事項を確認する。

- main という文字が存在するか
- printf という文字が存在するか

---

## 考察

以下について考える。

1. C言語はそのまま実行されているのか。
2. CPUはC言語を理解できるのか。

---

# 演習2 Pythonプログラムを観察する

## Step 1

以下のサイトへアクセスする。

https://replit.com/

Googleアカウント等でログインする。

---

## Step 2

「Create Repl」を選択する。

言語として

```text
Python
```

を選択する。

---

## Step 3

以下のコードを入力する。

```python
print("Hello Python")
```

---

## Step 4

Runボタンを押す。

---

## Step 5

出力結果を確認する。

例

```text
Hello Python
```

---

## 考察

次について考える。

- Pythonを実行したのは誰か
- PythonプログラムはCPUが直接実行しているのか

---

# 演習3 Javaを観察する

## Step 1

Replitで新しいプロジェクトを作成する。

言語

```text
Java
```

を選択する。

---

## Step 2

次のコードを入力する。

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

---

## Step 3

実行する。

---

## Step 4

出力結果を確認する。

---

## 考察

次について考える。

- Javaプログラムは誰が実行しているのか
- C言語との違いは何か

---

# 演習4 JavaScriptを観察する

## Step 1

Replitで新しいプロジェクトを作成する。

言語

```text
Node.js
```

を選択する。

---

## Step 2

次のコードを入力する。

```javascript
console.log("Hello JavaScript");
```

---

## Step 3

Runボタンを押す。

---

## Step 4

出力結果を確認する。

---

## 考察

次について考える。

- JavaScriptは誰が実行しているのか
- Webブラウザ内のJavaScriptとの違いは何か

---

# 演習5 実行経路を比較する

以下の表を完成させる。

|言語|実行主体|
|---|---|
|C| |
|Python| |
|Java| |
|JavaScript| |

---

# 演習6 図を作成する

PowerPoint、draw.io、Visioなどを用いて、次のいずれかの図を作成する。

例1

```text
hello.c
↓
コンパイラ
↓
実行ファイル
↓
実行
```

例2

```text
hello.py
↓
Python
↓
実行
```

作成した図は

```text
lesson01/images/
```

に保存する。

推奨ファイル名

```text
execution_flow.png
```

---

# 提出不要

本日の演習結果は提出不要である。

ただし、第13回終了後に提出する最終レポート作成時に使用するため、作成した図および考察は保存しておくこと。

---

# 本日のまとめ

本日の重要なキーワード

- ソースコード
- コンパイル
- インタプリタ
- 実行ファイル
- プロセス

次回は、

「コンパイル時に何が起こっているのか」

を詳しく観察する。
