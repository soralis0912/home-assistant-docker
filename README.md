# home-assistant-docker

Home Assistant (Container 版) + Tailscale + Mosquitto の compose 定義。

## 構成

| service | ネットワーク | 用途 |
| --- | --- | --- |
| `homeassistant` | `service:tailscale` | HA 本体。tailnet 経由でのみ到達可能 |
| `tailscale` | bridge | `tailscale serve` で HA を tailnet に公開 |
| `mosquitto` | bridge | MQTT ブローカー。LAN 側にも 1883 を公開 |

HA は tailscale の netns に同居するため、LAN には一切ポートを出していない。
一方 Mosquitto は tailnet に参加できない LAN 上のクライアントから接続される
必要があるので、ここだけ LAN 側に publish している。

HA から Mosquitto へは同一 compose network 上の `mosquitto:1883` で到達できる。
tailscale の MagicDNS が netns の resolv.conf を書き換えて名前解決が効かない
場合は、compose network の gateway アドレスかホストの LAN IP に切り替える。

## セットアップ

```sh
cp .env.sample .env
$EDITOR .env          # TS_AUTHKEY と MQTT_BIND_ADDR を設定
```

`MQTT_BIND_ADDR` にはホストの LAN IP を入れる。未設定なら `127.0.0.1` に閉じる。
**Docker の publish は ufw の INPUT を迂回する**ため、`0.0.0.0` にすると
`ufw` に何も足していなくても LAN 全体へ開く。意図的に絞ること。

### Mosquitto の認証情報

```sh
docker run --rm -it -v "$PWD/mosquitto/config:/mosquitto/config" \
  eclipse-mosquitto:2 mosquitto_passwd -c /mosquitto/config/passwd <user>
```

### 権限（これを忘れると起動しない）

コンテナ内の mosquitto は uid 1883 で動く。bind mount 先が別 uid 所有だと
ログ書き込みと passwd 読み込みに失敗して起動時に終了する。

```sh
sudo chown -R 1883:1883 mosquitto/data mosquitto/log
sudo chown 1883:1883 mosquitto/config/passwd
sudo chmod 0600 mosquitto/config/passwd
```

### 起動

```sh
docker compose up -d
```

## Home Assistant 側

MQTT 統合を追加し、ホスト `mosquitto` / ポート `1883` / 上で作った認証情報を指定する。
MQTT Discovery 対応デバイスは自動的にエンティティ化される。
