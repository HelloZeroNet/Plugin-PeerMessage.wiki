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

## Login via ZeroID

However, the identity address you see is just random - it's generated for this very site, not by ZeroID or another auth provider. So, let's add login via ZeroID:

```javascript
zeroFrame = new ZeroFrame();

// Login to ZeroID
zeroFrame.cmd("certSelect", [["zeroid.bit"]]);

function sendMessage(text) {
    zeroFrame.cmd("peerBroadcast", {text, privatekey: false});
}

zeroFrame.onRequest = function(cmd, message) {
    if(cmd == "peerReceive") {
        let text = message.params.message;
        let identityAddress = message.params.signed_by;
        console.log(identityAddress + ":", text);
    }
}
```

Now you will be asked to log in to ZeroID, and when you do, you can send messages with your ZeroID auth address (e.g. `1Cy3ntkN2GN9MH6EaW6eHpi4YoRS2nK5Di` - `gitcenter@zeroid.bit`, not `1PYMrwZdN79PCEvjZXo6kyfPYCc2E3AFQR` - some random string).

## Usernames

Now let's show usernames instead of identity addresses. To do so, we must add another property to [[p2p.json]]: