# Shape Train

Drag each wooden shape into its wagon. Toot toot! A multiplayer starter game from [Multiplayer Agent](https://multiplayeragent.com) for little kids (ages 2 to 5), played alone with animal buddies or together with a grown-up or a sibling on another device: 2D, co-op, 1–4 players.

![Shape Train](poster.jpg)

## How it plays

A little steam train stops with a shape-hole in every wagon; your child drags the matching wooden shapes in, and when every wagon is full the train toots and chugs off and the next one rolls in. No reading needed, nothing to lose, and a drawn hand shows what to do.

A shape dropped on the wrong wagon wobbles and hops back home, with a soft "boop". After two wrong tries its wagon glows and bounces. Every train is a little different: three to five wagons, different shapes and colours, and an extra shape or two that fits nothing this time. In some trains each wagon and its shape share a colour, as a helper.

**Controls:** Drag with one finger (several fingers work at once); the mouse works too. The 🔊 button turns sound and spoken shape names off.

## Make it yours in the Game Builder

Open the [Game Builder](https://multiplayeragent.com), choose **Start from a starter game** and pick Shape Train. It opens as version 1 in your studio, ready to play and publish. Then ask for changes, for example:

- Make it a fire truck with ladders instead of a train
- Add a purple wagon, my child's favourite colour
- Count the wagons out loud when the train leaves

## Run it yourself

1. Get a free publishable key (`pk_…`) at [multiplayeragent.com](https://multiplayeragent.com).
2. In `index.html`, put it in place of `pk_REPLACE_ME` in the `MP_CONNECT` block.
3. Open `index.html` in a browser. No build step and no server needed.

Without a key it still runs, offline with the animal buddies.

## How it is built

- One `index.html`. The comment at the top of the script maps the code and explains the multiplayer.
- **Bots:** Animal buddies carry a shape now and then, and leave the last wagon for your child.
- **Live sync:** You see each other's fingers as animal buddies, and every shape that goes in, at once.
- **Host-run rounds:** One player's browser runs the train and checks every drop; if it leaves, the next takes over.
- **Collects nothing:** no names, no chat, no scores, no logins, no saves. Each player is just an animal buddy with a colour.
- `?attract` runs it offline with buddies only. The preview video is recorded from it.

## License

MIT.
