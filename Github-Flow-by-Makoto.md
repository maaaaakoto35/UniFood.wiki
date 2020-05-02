# マージの仕方
### 個人のブランチをpullする
$ git pull origin charging/<>

### 変更を追加する
$ git add .　<br>
$ git commit -m "[ブランチ名] 変更点"<br>
$ git push origin charging/<><br>
変更点の例) fix index, add sql.......<br>

### 開発ブランチに入る
$ git checkout develop

### 開発ブランチをpullする
$ git pull origin develop

### 個人のブランチをマージする
$ git merge charging/<><br>
$ git commit -m "[develop] merged by <>"

### 開発ブランチをpushする
$ git push origin develop

### !!!!!!必ず自分のブランチに戻る!!!!!!!!!!
$ git checkout charging/<>

------------------------------------------------------------------------------------------------------------------
以下は個人のmacに仮想環境を立てている場合。立ててない場合は藤原に反映を確認してください

### 開発環境に入る
$ ssh UniFood<br>
$ cd /var/www/UniFood

### 開発環境でpullをする
$ git pull origin develop


## gitの管理でミスをするのは当たり前、pullするのを忘れたりdevelopブランチで開発したり、、その時はまず連絡!!































