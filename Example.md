```rb
Client.talk.send(:api_sendMessage, text: "text", to: "mid/gid")

Client.talk.send(:api_deleteOtherFromChat, chatMid: "gid", chatMid: "mid")
```
**For more reference please read [talkApi](https://github.com/TakagiChan/line-rb/blob/master/lib/linerb/api/talkApi.rb)**