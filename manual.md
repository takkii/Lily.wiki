### Lily (ラックライフ: 曲名より)

英語でユリ(lily)のこと

#### マイマクロの保存先

> $HOME/Library/Containers/com.collabora.libreoffice-free/Data/Library/Application\ Support/LibreOfficeVanilla/4/user/Scripts/python

#### 実際に LibreOffice で作成されるディレクトリ

> $HOME/Library/Containers/com.collabora.libreoffice-free/Data/Library/Application\ Support/LibreOfficeVanilla/4/user/

#### ディレクトリ操作

```markdown
cd $HOME/Library/Containers/com.collabora.libreoffice-free/Data/Library/Application\ Support/LibreOfficeVanilla/4/user/

mkdir Scripts

cd $HOME (任意のユーザディレクトリ)

git clone https://github.com/takkii/Lily.git

cd Lily

mv python \$HOME/Library/Containers/com.collabora.libreoffice-free/Data/Library/Application\ Support/LibreOfficeVanilla/4/user/Scripts
```

_※ マイマクロのためにディレクトリ操作すると Calc で実行することができる_

#### LibreOffice 側で拡張機能 APSO を検索

_→ (インストールまたは既存 APSO を使う)_

[ メモ ]

```markdown
動作
・Python の標準機能は使える
・LibreOffice で Calc ではシートに反映できる

マイマクロ
・Hello.py は、Hello などの文字列操作を行う
・Num.py は、数字の四則演算を行う
```

#### Ubuntu 18.04以上

[PyUNO](https://wiki.documentfoundation.org/Macros/Python_Guide/Introduction/ja)

※ 上記、ドキュメントを参照しLibraOfficeにpythonを導入する。