# Setting up LavaLink with an Internal LavaLink server

 * Create an [application.yml](https://github.com/freyacodes/Lavalink/blob/master/LavalinkServer/application.yml.example) in the root directory of the project and change the host address to **127.0.0.1**
 * Download the latest **LavaLink** jar from [here](https://github.com/Cog-Creators/Lavalink-Jars/releases) and place it in the project's root directory (same directory as application.yml)
 * Open a separate terminal in the root directory and run **java -jar LavaLink.jar**
 * Set the value of the `"lava_host"` to `"127.0.0.1"` in your `config.json`
 * Set the value of `"lava_pass"` to `"youshallnotpass"` in your `config.json`
 * Set the value of `"lava_port"` to `2333` in your `config.json`
 * Set the value of `"lava_secure"` to `true` in your `config.json`