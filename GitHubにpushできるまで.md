```
git config --global user.name ono
git config --global user.email ono@example.com
git remote set-url origin git@github.com:teru01/isucon9-gcp.git
```

git add, commitする（どれをadd, ignoreすべきか要注意）
deploy key が600で~/.ssh/id_rsaにあるか確認

```
git push -u origin master
```

# つながらないとき

これでチェック
```
ssh -i <path_to_privatekey> -T git@github.com
```