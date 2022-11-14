# MFA / 2段階認証の設定手順
MFA は Multi Factor Authentication の略で、日本語では 2段階認証・多段階認証と呼ばれます。

通常の ID とパスワードに加えて、携帯に表示される6桁の番号で認証します。携帯を持っていることが、その人本人であることの証明になります。

**携帯を買い換えたり、無くしたり、壊したりした場合、そのアカウントにログインする方法が無くなってしまいます。** これを避けるため、通常は各サービスで復旧用のコード(リカバリコード)が発行されます。リカバリコードは印刷するなどして、大事に保管しておいてください。

## スマホに Authy をインストールする
MFA 用のアプリを入れます。基本的には Authy を使ってください。
- [https://www.authy.com/](https://www.authy.com/)

インストール手順は以下を参照。

- [http://dev.classmethod.jp/cloud/aws/authy/](http://dev.classmethod.jp/cloud/aws/authy/)

Authy は Authy 用のパスワードと電話番号から、設定のリカバリができます。リカバリコードを使わずに設定を引き継げるので、携帯を変えた時に非常にラクです。(Authy 用のパスワードを忘れると困るので、時々忘れていないかどうかダイアログで聞かれます)

Authy 以外のアプリ、例えば Google Authenticator を使う場合、携帯を変えたときに各サービスでリカバリ作業が発生することを覚えておいてください。

## Authy の設定確認
↓電話番号とメールアドレスが正しく設定されているか確認してください。

![auth01](https://user-images.githubusercontent.com/40651991/44956219-72bfd900-aefb-11e8-809f-734ba582b8f1.png)

↓バックアップをオンにしてください。

![auth02](https://user-images.githubusercontent.com/40651991/44956220-74899c80-aefb-11e8-956f-795fbed62a56.png)

↓マルチデバイスをオンにしてください。新しい携帯に引き継ぐ際に、ここにデバイスが追加されます。古い携帯、使っていないデバイスは消してください。

![auth03](https://user-images.githubusercontent.com/40651991/44956221-75bac980-aefb-11e8-81bf-66bd027bd514.png)

