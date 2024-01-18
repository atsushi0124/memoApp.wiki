## メモアプリの各画面

### サインイン画面
![サインイン](https://github.com/atsushi0124/mavs-task/assets/71283865/50113f73-cc7a-4449-be3f-d86f35309117)
![サインイン_バリデーション](https://github.com/atsushi0124/mavs-task/assets/71283865/98b97f8b-6295-42f5-9f54-eb88632f979b)

【frontend/src/pages/signin.vue】

① テキストボックスにメールアドレスを入力します。 sample@test.com

② テキストボックスにパスワードを入力します。 password

③ 一度メールアドレスを入力し、削除すると 「メールアドレスを入力してください」 と表示します。

④ 一度パスワードを入力し、削除すると 「パスワードを入力してください」 と表示します。

⑤ メールアドレスとパスワードが合っていた場合は、メモ一覧画面に遷移します。



### メモ一覧画面
![スクリーンショット-2024-01-17-19 54 39](https://github.com/atsushi0124/mavs-task/assets/71283865/28bc2f2e-2f99-4d74-b0cc-4bad3a578fa5)
![削除](https://github.com/atsushi0124/mavs-task/assets/71283865/36b58edd-0eb1-49b0-9437-27dedabf128a)

【frontend/src/pages/index.vue】

① クリックすると、「/createArticle」に遷移
userStore.idに値があれば、nullにし、遷移します。
userStore.idに値がなければ、そのまま遷移します。

② ここにDB　「article」 から取得した値を表示
各記事をクリックすると、更新することが出来ます。

③ ゴミ箱アイコンをクリックすると、⓶をクリックしても更新ページに遷移せず、選択モードになります。
「削除ボタン」、「キャンセルボタン」が表示されます。

④ ログアウトボタンをクリックすると、ログアウトされサインインページに遷移します。

⑤ ③をクリックすると、各記事を選択することが出来ます。

⑥ ⑤で記事を選択し、「削除」　を押すことで、記事を削除することが出来ます。
「　キャンセル」を押すことで、選択モードを解除することが出来ます。



### メモ作成 or 更新画面
![メモ作成](https://github.com/atsushi0124/mavs-task/assets/71283865/53cac352-a7c7-4c4d-82d5-cd45acd16f59)
![メモ_バリデーション](https://github.com/atsushi0124/mavs-task/assets/71283865/7b121edc-f04e-4fcd-adb5-2469fbb43027)

【frontend/src/pages/createArticle.vue】

① input要素にタイトルを入力します。

② textarea要素に内容を入力します。

③ ①、②に入力をし、③を押します。
①、②に値が入っていない場合は④、⑤が表示されます。

④ タイトルが入力され、値が削除されると表示されます。

⑤ 内容が入力され、値が削除されると表示されます。

⑥userStore.idに値がある場合、「article」にある「id」と「userStore.id」が同じ値のとき、①、②に値を表示します。
