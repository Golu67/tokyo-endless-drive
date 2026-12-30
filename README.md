# Tokyo endless drive

Play: https://golu67.github.io/tokyo-endless-drive/

An endless 3D driving game through a neon Tokyo street, in a single HTML file. Build a car in the garage, then dodge traffic at night, in the rain, in the snow or at sunset. Jump off orange ramp trucks, stomp cars, beat the police and finish missions. Missions pay coins for upgrades in the garage shop: nitro, handling, engine, armour and a star magnet, plus two extra cars. Every car handles differently, and snow and rain are slippery. Pick a map: Tokyo, the bay bridge, cherry blossoms under Mount Fuji, the coast road, an endless neon tunnel, or the daily map, which changes every day and is the same for everyone. Wrap your car in flames, camo, blossoms and more. Grab power-ups (shield, double coins, mega magnet), and come back each day for a new daily challenge. Race a friend online with a 5-letter code, in traffic or on an empty road full of obstacles. You can also race the computer. One-life mode has no hearts and pays double coins, Distraction-free mode hides the stars, missions, police, rivals and pop-ups, and mashing W after a crash can sometimes put you back in control (not in one-life mode), and the leaderboard keeps your best runs in your own browser. Races between friends connect the two browsers directly; the free PeerJS service matches the code.

Controls: arrows, A/D or drag to steer (tap for one lane), S to brake, brake while steering to drift, Space for nitro, H horn, F slow mode (half speed, half points, not in races), C camera (including the driver's seat), N next song, M sound, P pause, 1 to 4 for quick messages in a friend race. Phones get touch buttons. Xbox and PlayStation style controllers work too: left stick steers, right trigger is nitro, left trigger brakes, and the menus work too.

Made with three.js. All textures and music are generated in the browser.
## Accounts

Players can make an account with a name and a password to keep their coins, cars and best score on any device. Accounts use Firebase (project `tokyo-endless-drive`). The key in `index.html` is public by design. `firestore.rules` decides who can read or change what: players can only save their own progress, and only owners can see all players, change progress or ban. An owner is a document in `owners` named with that player's user ID, added by hand in the Firebase console.

## Street rivals and cars

Rivals pull up next to you while you drive. Beat them over 800 m for coins. There are eight, ending with Kyle.

New cars to save up for: Tora, Oni, Rai and Ryu. Accounts save them too.

## Mountain endless flight

Play: https://golu67.github.io/tokyo-endless-drive/jets/

The jet version, in `jets/index.html`. Fly through endless mountain canyons and dodge rock towers, arches, stone beams, balloons, other jets and missiles. Six jets, four worlds, missions and coins. Modes: three hearts, one life, free flight, Strike (shoot down tanks, flak guns, missile trucks, gunboats, helicopters and bases) and 1v1 chase, where one player flies the jet and a friend with the code flies the missile. The computer can play either side too. Controls: WASD or arrows steer, Space boosts, Q and E barrel roll (which shakes off missiles), F drops flares (up to three flares, and they refill), J or Z guns and K or X missiles in Strike, C or 1 to 5 camera (chase, close, cockpit, nose, wing), M next song, P pause. The music tab on the left picks from eight songs. Dragging, touch buttons and controllers work too.
