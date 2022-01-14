# MC server 開発メモ

## Plugin 管理

参考：https://mcpoteton.com/mcplugin/geysermc#index_id6

1. プラグインをダウンロード

```shell
cd /opt/minecraft_server/plugins

# remove existing files
rm Geyser-Spigot.jar floodgate-spigot.jar

# dl
wget https://ci.opencollab.dev//job/GeyserMC/job/Geyser/job/master/lastSuccessfulBuild/artifact/bootstrap/spigot/target/Geyser-Spigot.jar

wget https://ci.opencollab.dev//job/GeyserMC/job/Floodgate/job/master/lastSuccessfulBuild/artifact/spigot/target/floodgate-spigot.jar

# 所有者&グループ変更
chown minecraft:minecraft Geyser-Spigot.jar
chown minecraft:minecraft floodgate-spigot.jar
```

2. MC server を再起動
