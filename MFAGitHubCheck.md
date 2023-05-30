# GitHub 2段階認証 確認事項

2段階認証を設定した状態で、**携帯をなくしたり、壊したり、買い換えた場合**、二度と GitHub にログインできなくなります。以下の手順でそのような事態を避けることができます。必ず確認を行ってください。

2段階認証で使用するアプリケーションなど、基本的な事柄については、こちらをお読みください。

まだ GitHub に2段階認証を設定していない場合は、[こちら](https://github.com/Jpc-ltd/jpc_library/wiki/MFAGitHub) の手順で設定してください。

その後、以下のご確認をお願いします。 **確認が終わるまでは、GitHub からログアウトしないでください。**
<br><br>
## 1. "Two-factor authentication" の設定画面を開く

↓右上のアイコンから Settings をクリック。

![44951637-1bdae500-aea4-11e8-89fb-d8ab07c6dbe2](https://github.com/wwwxqj933/doc/assets/23113375/fda9b2eb-9afe-4b41-9372-5abeb03fb683)

↓Security をクリック。Setup two-factor authentication をクリック。

![auth06](https://user-images.githubusercontent.com/40651991/44951754-c0125b00-aea7-11e8-9147-2f1d7f7bfb6b.png)

で以下の URL が開きます。

https://github.com/settings/two_factor_authentication/configure

まだ 2 段階認証を設定していない場合は、こちら を参考に設定してください。

## 2. リカバリコードを確認する

![auth07](https://user-images.githubusercontent.com/40651991/44951762-01a30600-aea8-11e8-8c0a-c7ff82131316.png)

View Recovery Codes をクリックして、手元に保存されているリカバリコードと一致するかどうか確認してください。

もし、どこに保存したかわからない場合は、 Generate new recovery codes で再生成し、再生成した旨と日付のメモと一緒に改めて保存し直してください。紙に印刷して、紛失しない安全な場所に保管するか、1 Password 等で暗号化してクラウド上に保存してください。

## 3. SMS 用の番号を確認する

Fallback SMS number に自分の携帯の番号が表示されているかどうかを確認してください。

表示されていない場合は、登録してください。

![auth08](https://user-images.githubusercontent.com/40651991/44951770-38791c00-aea8-11e8-8dba-9670b560a0ca.png)

- Phone Number には 0 から始まる電話番号を入力してください
- 入力してもメッセージが送られてこない場合、携帯キャリアの制限がかかっていないかご確認ください
  - [http://www.softbank.jp/mobile/support/antispam/settings/indivisual/fromoversea/](http://www.softbank.jp/mobile/support/antispam/settings/indivisual/fromoversea/)
  - [https://www.au.com/support/service/mobile/trouble/forestalling/mail/sms-spam/](https://www.au.com/support/service/mobile/trouble/forestalling/mail/sms-spam/)
  - [https://www.nttdocomo.co.jp/info/spam_mail/sms/](https://www.nttdocomo.co.jp/info/spam_mail/sms/)
  - [https://www.nttdocomo.co.jp/service/sms/usage/](https://www.nttdocomo.co.jp/service/sms/usage/)
    - [http://blog.pg1x.com/entry/2014/09/27/224710](http://blog.pg1x.com/entry/2014/09/27/224710)

携帯に6桁の番号が送られてくるので、入力します。

![auth09](https://user-images.githubusercontent.com/40651991/44951778-7bd38a80-aea8-11e8-819e-0ee48d9540eb.png)

## 4. リカバリコードが保存済み、SMS に携帯の番号を登録済みになったら

これで、携帯をなくしたり買い換えたときに再ログインできます。

Authy を使っている場合は、リカバリコードや SMS を使わずに、Authy が保存しているバックアップから復旧できます。いざという時には、先にバックアップからの復旧をお試しください。

もし、何らかの理由で二段階認証を無効にして再度有効にした場合、リカバリコードが変わります。もう一度最初から、このページに書かれた確認を行ってください。
