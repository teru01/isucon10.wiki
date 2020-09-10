## 結論

無効化する．ただしルールで禁止されるかもしれない（踏み台がいるなど今回はセキュリティ厳しそうなので）

```
sudo ufw disable
Firewall stopped and disabled on system startup
```

## あるポートにだけ通す

任意ホストから`<port>`への通信を許可
```
sudo ufw allow from 0.0.0.0/0 to any port <port>
sudo ufw reload
```

