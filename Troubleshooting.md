# Startup Errors

The following are troubleshooting steps you can try to debug certain problems when starting **hubot-rafiki**:

```
[Tue Aug 16 2016 16:23:50 GMT+0000 (UTC)] DEBUG Loading adapter flowdock
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] INFO Ignoring all messages from user ids 0
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Loading scripts from /opt/hubot-rafiki/scripts
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/alias.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/applause.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/calendar.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/catfacts.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/dice.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/example.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/flowdock.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/fun.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/gangnam.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/giphy.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/hangman.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/reddit-top.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Parsing help for /opt/hubot-rafiki/scripts/support.coffee
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Loading scripts from /opt/hubot-rafiki/src/scripts
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] DEBUG Loading external-scripts from npm packages
[Tue Aug 16 2016 16:23:51 GMT+0000 (UTC)] ERROR Error loading scripts from npm package - TypeError: require(...) is not a function
  at Robot.loadExternalScripts (/opt/hubot-rafiki/node_modules/hubot/src/robot.coffee:401:11, <js>:272:39)
  at /opt/hubot-rafiki/node_modules/hubot/bin/hubot:152:11, <js>:159:26
  at FSReqWrap.readFileAfterClose [as oncomplete] (fs.js:380:3)
```

You could be receiving the `TypeError: require(...) is not a function` error because the `index.coffee` file in the `hubot-freshdesk` node module is blank.