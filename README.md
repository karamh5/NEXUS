<p align="center"><img src="assets/banner.svg" alt="NEXUS" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-e5e7eb?style=for-the-badge&logo=html5&logoColor=white&labelColor=14181d" alt="HTML5">
  <img src="https://img.shields.io/badge/JavaScript-e5e7eb?style=for-the-badge&logo=javascript&logoColor=white&labelColor=14181d" alt="JavaScript">
  <img src="https://img.shields.io/badge/Python-e5e7eb?style=for-the-badge&logo=python&logoColor=white&labelColor=14181d" alt="Python">
</p>

<h3 align="center">Study, training, language, chess, reading and the daily plan in one black-and-white app.</h3>

<p align="center"><img src="assets/chess-learn.jpg" alt="The Chess section: a position on the board with the reason for the move beside it" width="100%"></p>

NEXUS is a lifestyle tracker I open from my phone. Each part of my routine is its own section, one at a time, in black and white with nothing decorative. Every log lives in the app's own database, so nothing sits in a notes file or a spreadsheet somewhere else.

## What is in it

- **Today.** The day on one page: the plan for mind and body, weather, prayer times, tasks and a short research digest.
- **Study.** A timer for focused sessions.
- **Career.** The projects and applications I am working on.
- **Gym.** A split per day, sets logged in pounds, a food tab with calories and protein against daily targets, body weight over time, progress and history.
- **Care.** The daily routine and what is in stock at home.
- **French.** A bank of about a thousand words, practised as multiple choice, plus phrases to say out loud and situations.
- **Chess.** An opening repertoire as a tree, a step-through that explains each move, and a board to play it.
- **Bits.** Short comedy bits.
- **Content.** A piano chord finder for any song of choice and a French meme generator for social media.
- **Read.** The books I am working through, each with its own cover, and the passages I am applying to my life.
- **Dhikr.** Remembrance of God's blessing and to keep God present in my daily life.


## See it

<table>
  <tr>
    <td width="50%"><img src="assets/chess-tree.jpg" alt="The Chess repertoire tree"><br><sub><b>Chess.</b> Every reply to 1.e4, ranked by how much it matters.</sub></td>
    <td width="50%"><img src="assets/read.jpg" alt="The Read shelf"><br><sub><b>Read.</b> The shelf, with a cover for each book and what to memorise.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/gym.jpg" alt="The Gym log"><br><sub><b>Gym.</b> Pick the day's split, log it, track it.</sub></td>
    <td width="50%"><img src="assets/french.jpg" alt="French practice"><br><sub><b>French.</b> A card, four answers, and a bank that keeps growing.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/study.jpg" alt="The Study timer"><br><sub><b>Study.</b> Set the minutes and start.</sub></td>
    <td width="50%"><img src="assets/research.jpg" alt="The daily research digest"><br><sub><b>Research.</b> A short digest at the bottom of Today.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/food.jpg" alt="The Food tab"><br><sub><b>Food.</b> Type an amount in grams, cups, tablespoons or scoops, against a daily target.</sub></td>
    <td width="50%"><img src="assets/dhikr.jpg" alt="The Dhikr hill climb"><br><sub><b>Dhikr.</b> Ninety-nine dhikr to the finish line.</sub></td>
  </tr>
</table>

## How it is built

A single page of HTML and JavaScript, with one file per section. A scheduled Python job writes each morning's plan into the app's database, and the Today page reads it from there.
