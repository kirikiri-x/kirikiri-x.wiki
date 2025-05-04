このインターフェースは，WindowクラスとLayerクラス以外で描画されるべきユーザーインターフェース（これをシステムUIと呼びます）を表示するのに使用されます．

このインターフェースの実装は必須です．

## `show_dialog` 関数
```cc
virtual void show_dialog(const ttstr &title, const ttstr &message) = 0;
```

タイトルとメッセージが記載されたダイアログを表示します．

### 引数
- `title` ... タイトル
- `message` ... メッセージ

### 期待する挙動
以下の例のように，タイトルとメッセージが適切なUI要素に配置されてユーザーに表示される．

![image](https://github.com/user-attachments/assets/b4e8a9ce-f675-4564-a6c7-3f8928f8b921)


### フォールバック実装の挙動
なし

## `show_version_dialog` 関数
```cc
virtual void show_version_dialog() = 0;
```

ランタイムのバージョン情報などが記載されたダイアログを表示します．

### 期待する挙動
以下のように，`LibRuntime::KrkrRuntime::about_text()` の文字列を表示し，ユーザーが何らかの形でダイアログを閉じることができる．それ以外の機能（環境情報をクリップボードにコピーなど）はプラットフォーム毎に任意で実装できます．

> [!TIP]
> GTKなど，About専用のダイアログがUIライブラリ側で用意されている場合は，それを使用するのがよいでしょう．

![image](https://github.com/user-attachments/assets/0d1b0259-f0f0-4e99-991c-dc138b880365)

### フォールバック実装の挙動
なし
