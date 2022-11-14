# マークダウン記法のサンプル

## 記号の読み方
- 「`」→ バッククォート（Shift + @）
- 「~」→ チルダ（Shift + ^）
- 「\」→ バックスラッシュ（&yen;マーク）

　
# 見出しレベル1（h1）
## 見出しレベル2（h2）
### 見出しレベル3（h3）
#### 見出しレベル4（h4）
##### 見出しレベル5（h5）
###### 見出しレベル6（h6）
　
## 箇条書き（番号無しリスト）
- 箇条書き
- 箇条書き
  - 箇条書き
  - 箇条書き
- 箇条書き
　
## 箇条書き（番号有りリスト）
1. 箇条書き
   1. 箇条書き
   2. 箇条書き
2. 箇条書き
3. 箇条書き
　
## インラインコード
※パスやファイル名で使用<br>
`index.html`<br>
`/root/directory/aaa/bbb/sample.html`
　
## コード（シンタックスハイライト有り）
```html
<section class="test">
コード表示のテスト
</section>
```

```css
.test {
  font-size: 1.5rem;
  color: red;
  width: 100px;
  height: 100px;
}
```

## コード（シンタックスハイライト無し）
```
<section class="test">
コード表示のテスト
</section>
```
　
## 太字
**テキスト**
　
## 斜体
*斜体*
*Italic*
　
## 斜体
***強調&斜体***
***Strong&Italic***
　
## 打消し線
~~テキスト~~
　
## 水平線
***
---
　
## 改行
行間に空行
　
## マークダウンのエスケープ
\（バックスラッシュ）
　
## チェックボックス
- [ ] チェック無し
- [x] チェック有り
　
## 引用
※テキストを選択して`R`を押す

![quick-quoting](https://user-images.githubusercontent.com/40651991/47404888-1a35eb00-d78a-11e8-806a-9d3299cafbb5.gif)

## テーブル
| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       | This        | This         |
| column     | column      | column       |
| will       | will        | will         |
| be         | be          | be           |
| left       | right       | center       |
| aligned    | aligned     | aligned      |