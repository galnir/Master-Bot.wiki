# Setting Up LavaLink with a Replit server
[![image](https://repl.it/badge/github/DarrenOfficial/lavalink-replit)](https://replit.com/github/DarrenOfficial/lavalink-replit)

## Instructions
 * Clicking the button above, signing up or logging in and waiting for repl.it creates your lavalink project
 * Once everything is done, click the "Run" button and keep waiting for it until you see the link on the right corner like mine
![](https://user-images.githubusercontent.com/69381154/147846295-0b77285f-882c-4801-b903-0d261f4525c4.jpg)
✍Notes: Your lavalink repl.it's link will like this: https://lavalink-replit.<yourusername>.repl.co

## Setting bot
 * The default port to connect is 443 and the default password is `maybeiwasboring`
 * Open your bot project folder, click on `config.json`:
 * For `"lava_host"` in your `config.json`, set the value to `"lavalink-replit.<yourusername>.repl.co/metrics"`
 * For `"lava_pass"` in your `config.json`, set the value to `"maybeiwasboring"`
 * For `"lava_port"` in your `config.json`, set the value to `443`
 * For `"lava_secure"` in your `config.json`, set the value to `true`

➤ It should be like this:
```
 "lava_host": "lavalink-replit.<yourusername>.repl.co",
 "lava_pass": "maybeiwasboring",
 "lava_port": 443,
 "lava_secure": true,
```

### How to keep the replit on with freshping
Go to [freshping](https://www.freshworks.com/website-monitoring/), and set HTTP request to your discord bot I.e. `https://lavalink-replit.<yourusername>.repl.co` and it should show that it's online.
![](https://camo.githubusercontent.com/dae867137d9f7289637a8835f4ca723477c675fdf3ac78adc485b3a5a8948468/68747470733a2f2f64617272656e6e617468616e61656c2e636f6d2f63646e2f38373345334142342d383836322d343941322d423546362d3541304239374533424346312e6a706567)
