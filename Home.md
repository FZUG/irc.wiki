The official IRC channel of FZUG is `#fedora-zh` at the Libera.Chat IRC network. The one at freenode is being phased out.


### Bots

Zodbot: https://fedoraproject.org/wiki/Zodbot

## Bridge

### Telegram

The IRC channel is two-way bridged to the Telegram group `@fedorazh` via the tg-fzh bot at IRC and fzugbot at Telegram. The source code of the bots is TeleIRC. To get infra support in case the bridge is not working correctly, we should file an issue at https://pagure.io/sig-teleirc/infrastructure/issue. The IRC side setup should be something like https://pagure.io/sig-teleirc/infrastructure/issue/26#comment-655389. Justin W. Flory (@jflory7 at Pagure.io) is the main contact here. We can reach out to Justin in urgent case or the normal process takes too long.

### Matrix

TBD

## User Doc

中文指南：https://fedoraproject.org/wiki/How_to_use_IRC/zh-cn

## Admin Cheatsheet

### Daily
```
/msg chanserv topic #fedora-zh BLAH 
```
The Textual IRC client allows you to edit topic via GUI.

### Spam
```
# Unregistered nicks will be quieted (they can still join/leave)
/mode #fedora-zh +q $~a
# See the list of quieted user patterns
/mode #fedora-zh +q

# Only registered nicks can join #your_channel
/mode #your_channel +r
# See the list of channel modes
/mode #your_channel
```

Refs:
- https://nedbatchelder.com/blog/201808/fighting_spam_on_freenode.html
- http://help.dal.net/events/servhelp/annoyances.html
- https://gist.github.com/jjasghar/257263196a8219490252

## Manage Admin

Need at least `+f` privilege to do this:
```
/msg chanserv flags #fedora-zh nick/host +ARfiorstv
```

Current admins:
- alick
- zsun
- asaba

Besides, there are fedora wide admins: nirik, nb, spot

## Channel Setup

File issues to #fedora irc admins at https://pagure.io/irc/