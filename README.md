# Hughs’s Scattergories

A phone-friendly word party game. Spin the wheel for a letter, then write an answer for each of 3 categories before time runs out. Only answers nobody else wrote will score.

## Play

Open `index.html` in any browser. There is nothing to install or build.

- **Play online:** two to ten players, each on their own phone. One player creates a room and shares its code or link.
- **Solo:** play against one to three computer rivals.
- **Pass the phone:** two to ten players take turns on one phone.
- **Pen and paper:** the phone spins, shows the list and keeps time.

Players enter their names, then wait in the queue until everyone has said yes.

## Good to know

- The wheel has 20 letters: no Q, U, V, X, Y or Z.
- Players can build a character from original parts: body, pattern, eyes, mouth, hats and hair, glasses and extras.
- Small spelling mistakes are fixed, and little words such as "The" are skipped.
- Answers are fact-checked against the game's own lists and Wikipedia. Open-ended categories only get a real-word check, and players can overrule any result. Answers that aren't in the game's lists are sent to Wikipedia as searches. The host can turn fact-checking off.
- The end screen shows everyone's answers and who wrote the same thing.
- The game in progress is saved in the browser.

## Online play

Messages between phones go through free public MQTT relays ([shiftr.io](https://www.shiftr.io/try), [EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker), [HiveMQ](https://www.hivemq.com/mqtt/public-mqtt-broker/) and [Mosquitto](https://test.mosquitto.org)), so there is no server to run and no account to create. The game uses whichever relay answers first.

- Messages are encrypted with a key made from the room code. The code is short, so treat this as light protection and don't type anything private.
- The relays are free test services with no guarantee of being available.
- The host's phone runs the game. If the host closes it, the game stops until they come back.

This is an unofficial fan game based on the classic Scattergories rules. Scattergories is a trademark of its owners, and this game is not connected to that game's publishers.

The spelling checker uses `words.txt`, made from the SCOWL and Hunspell English word list. See `WORDLIST-LICENSE.txt`.
