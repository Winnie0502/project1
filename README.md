# A Childhood, with a Stranger (Project 1)

**Jiawanning Li**, made together with **Yi Han**

**Demo video:** [Watch the video](docs/p1_final_video_58s.mp4)

**Try it online:** https://43-165-7-157.sslip.io/?room=yourname (two people open the same link)

## Short note

A Childhood, with a Stranger is a picture book for two players on two computers. In each round, they play rock paper scissors in front of the webcam. The winner is happy, the loser is sad, and a draw is calm. The two feelings open one page of a childhood story. After four rounds, the pages become one book. We used p5.js, ml5.js and Socket.io. Yi Han had the idea and wrote the code. I drew four whole scenes and one background in Procreate, wrote the dialogue for three scenes, and suggested changes after testing. Next, I would draw more scenes, so every game is different.

## Who did what

| Person | Work |
|---|---|
| **Jiawanning Li (me)** | Drew four whole scenes, with the characters and the backgrounds: picnic, pond, fridge and curtain. Drew the background of the handstand scene, and changed the pose of Yi Han's characters. Edited the background of the "girl leaves" scene in Procreate. Wrote the dialogue for the picnic, pond and swing scenes. Suggested changes after we tested the project. Explained why we chose childhood in the crit. |
| **Yi Han** | The idea, the early story and the rules. The code and the server. The faces, the hand icons, the characters in the handstand scene, and the other scenes. The rest of the text. |
| **Both of us** | What happens in each scene, testing each version, and the demo video. |

I also drew the backgrounds for four more scenes: bubbles, doll, telegraph pole, and a boy running after a truck. Yi Han drew the characters in them. These four pictures are not in the final version.

This repository is based on Yi Han's original repository: https://github.com/af3333Hy/childhood-with-a-stranger

## How it works

1. A picture book opens. It shows things from childhood and asks three questions.
2. Each player chooses a boy or a girl.
3. There are four rounds: summer, blackout, picnic and moving house. In each round, both players show rock, paper or scissors to the webcam.
4. ml5.js finds the hand in the webcam picture. The code counts the fingers and knows which hand it is.
5. The server waits for both hands. Then it sends the result to both computers, so the two screens show the same page.
6. At the end, the four pages become a book. The players can play again, or leave one memory of their own.

## How to run it

You need Node.js, a browser and a webcam.

1. Open a terminal in this folder.
2. Install the libraries:
   ```
   npm install
   ```
3. Start the server:
   ```
   node server.js
   ```
4. Open http://localhost:3000/?room=test in two browser windows, one for each player.

**To play alone**, open http://localhost:3000/?solo=1

**Keys:** 1, 2, 3 = play without a webcam. P = pause. R = restart.

## Files

| Folder or file | What is inside |
|---|---|
| `server.js` | The server that connects two players |
| `public/sketch_v6.js` | The main code |
| `public/lines.json` | The words on the screen |
| `public/assets/scenes` | The story scenes. I drew 04, 06, 11 and 12, the background of 07, and edited the background of 09 |
| `public/assets` | Other pictures, music and voices |
| `docs` | Demo video, photos and screenshots |
| `package.json` | The list of libraries |
| `my_drawings` | Screenshots of my drawings and layers in Procreate |

## Required software

1. Node.js
2. Express and Socket.io (`npm install` gets them)
3. p5.js and ml5.js (already in the `public` folder)

## How we used AI

1. **My drawings:** At the start, I used ChatGPT to make some first draft pictures, to see how the scenes could look. Then I drew the scenes myself in Procreate.
2. **The "girl leaves" scene (09):** Yi Han made the first background with an AI tool (Jimeng). Then I edited it in Procreate.
3. **Code (Yi Han):** Claude helped with the server and some parts of the main code.
4. **Pictures (Yi Han):** Some pictures started from AI images, and he edited them by hand. These are the objects in the opening book, and the second faces and two extra scenes (13 and 14).
