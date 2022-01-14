# MC server 開発メモ

## Plugin 管理

### GayserMC

https://ci.opencollab.dev//job/GeyserMC/job/Geyser/job/master/

```shell
cd /opt/minecraft_server/plugins

# remove existing file
rm Geyser-Spigot.jar

# dl
wget https://ci.opencollab.dev//job/GeyserMC/job/Geyser/job/master/lastSuccessfulBuild/artifact/bootstrap/spigot/target/Geyser-Spigot.jar
```