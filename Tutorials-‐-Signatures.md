This is what we'll get when we finish this tutorial:

```
                      +---------------------+ +------+
gitcenter@zeroid.bit: |                     | | Send |
                      +---------------------+ +------+


web/krixano@zeroid.bit: Hello!
```

---

## Identity address

1. Let's create a site and `p2p.json`, like specified in [[Tutorials ‐ Simple chat]].
2. Change `test.js`:

```javascript
zeroFrame = new ZeroFrame();

function sendMessage(text) {
    // send message "text" to everybody and sign it with your identity address
    zeroFrame.cmd("peerBroadcast", {text, privatekey: false});
}

zeroFrame.onRequest = function(cmd, message) {
    if(cmd == "peerReceive") {
        let text = message.params.message; // Get message itself
        let identityAddress = message.params.signed_by; // and identity address
        console.log(identityAddress + ":", text); // and print them
    }
}
```

Now you'll also see other's identity address in console.