# Shift Shock

Shift Shock is a same-day shift fixer. When a helper at a small volunteer event is absent, it finds the smallest reshuffle that keeps every post covered and explains each move in plain words. It is for the volunteer coordinator of a small event (school festival, community meetup, charity booth) with about 6 to 10 helpers.

## Try it

- Live demo: https://driedsandwich.github.io/shift-shock/
- Locally: download the repository and open `index.html` in a modern desktop browser. No install, no build step.
- Tests: open `tests.html` in the browser. It prints "ALL PASS" when the checks succeed.
- Demo video: https://youtu.be/skwT2I_C6ZE

## What it does

- Loads a "School festival" preset of 7 helpers (made-up names) on a duty board with five posts: Reception, Guide, Stage, Kitchen and First aid, plus a Floating column for helpers without a fixed post. Each post needs one person.
- Click a helper card to mark that helper absent. The card turns grey and the post they held turns red.
- "Find the smallest fix" finds the roster that covers every post and changes the fewest helpers' posts. Moved cards get numbered badges, and a numbered list gives a plain-words reason for each move, ordered so each move follows from the one before.
- If a post cannot be covered, an alert panel names the post, gives the reason, and shows the best partial plan.
- The preset is designed to show both cases: one absence that is fixed with 2 moves, and the absence of the only First aid helper, which is reported as "cannot be covered".
- Add helpers, tick skills and set posts (up to 10 helpers; duplicate names are refused). Reset returns to the starting roster.
- Export the new roster as CSV, as a PNG image of the roster text, or copy it as text.

## How it works

Shift Shock is a static page that runs entirely in the browser: HTML, CSS and plain JavaScript, with no build step, no external libraries and no network calls.

- `index.html`, `style.css`: layout and the duty-board look.
- `app.js`: state, drawing the board, animation, editing and exports.
- `core.js`: the rules engine, plain logic with no screen code so it can be tested on its own.
- `tests.html`: browser assertions on `core.js`.

The engine tries every assignment of present helpers to posts (at most 10 helpers and 5 posts, so this is small). It keeps the best one in this order: fewest helpers whose post changes, then fewest Floating helpers used, then name order. The order is fixed, so the same input always gives the same answer. If no assignment covers every post, it picks the one that covers the most posts by the same order. Each move gets a sentence of the form "X moves from A to B because ...".

## Limits

- One time slot, and each person covers one post. The preset needs one person per post; **Post needs** changes that to 0–10 for each post. A larger event would need a smarter method than exhaustive search.
- Cut from the proof of concept: multi-slot schedules, messaging helpers, accounts and saving to a server, preference or fairness scoring, and real staff data (the preset uses made-up names).
- Nothing is saved between visits. Reloading returns to the preset; CSV, PNG and text export are the only way to keep a roster. Nothing leaves the browser.

## How this was made

- The author is a Japanese speaker and not a software engineer. The idea was chosen by the author from nine candidates that another AI (OpenAI Codex) generated from the public hackathon brief.
- Planning: in Claude Code, the Devpost Learn Skill Pack's 1-start skill was run in the project folder, and `scope.md`, `prd.md` and `spec.md` were drafted from the Skill Pack's templates and instructions. Because of the deadline, the author asked the assistant to answer the product questions provisionally on the author's behalf. Those answers are marked [AI-provisional] in the documents. After submitting, the author reviewed them on 2026-10-27 and kept them all as written.
- The Skill Pack itself is not included in this repository. It is the event's [challengepost/learn-ai-basics](https://github.com/challengepost/learn-ai-basics) at commit `a0f0657`, installed into the project folder while building.
- Build: the code was written by OpenAI Codex, running on the author's own small home computer, from the spec. It was checked in a browser with the included `tests.html` before the demo was recorded.
- Planning documents: [devpost/scope.md](devpost/scope.md), [devpost/prd.md](devpost/prd.md), [devpost/spec.md](devpost/spec.md).
- Hosted on GitHub Pages. The demo video is a screen recording with English captions and no voice.

### In the author's words (added on 2026-11-05, after judging)

Drafted in Japanese by AI from the project records and common situations, then confirmed line by line by the author. English translation; the Japanese original follows each part.

#### Inspiration

- The situations below are close to my own experience. They do not happen only to me; I often see them around me.
  - At part-time jobs and events, someone taking the day off on the day itself, and struggling to fill their post.
  - A "domino effect," seen or caused, where moving one person left another post empty.
  - Looking for someone to cover a shift and passing the request around to many people.
  - Rushing to rework duty rosters or shifts in one's head or on paper.
- I chose this idea from nine candidates that another AI generated, picking one that would help with a problem at familiar, everyday events.
- I did not want to stop at one project; I wanted to try by submitting as many as I could.

Original (Japanese): 下の場面は自分の体験に近い。自分だけに発生でなく身の回りで見ることが多い。／アルバイトや行事で当日に休む人が出て持ち場の穴埋めに困った。／1 人を動かしたら別の持ち場が空く玉突きを見た（または起こした）。／シフトの代わりを探して何人にも連絡を回した。／当番やシフトの組み替えを頭の中か紙で急いで考えた。／別の AI が出した 9 案から身近な催しの困りごとに効く物を選んだ。／1 本で終わらせず出せる数を増やして挑戦したかった。

#### Challenges we ran into

- The registration and submission fields were in English, and each time I had to choose, I needed a translation and a recommendation.
- When I was asked about my "confidence" before building anything, I had nothing to judge it by.
- I submitted two projects starting about two hours before the deadline, so it was a race against time.
- I could not make time to answer the planning interview myself, so I had the AI answer provisionally.
- Right before submitting, saving stopped because of a field's character limit (255 characters).
- The steps that needed my own hands, such as switching to the account I use for posting videos, all piled up at the end.

Original (Japanese): 登録や提出の欄が英語で、選ぶたびに訳と推奨が要った。／作る前の時点で「自信」を聞かれても、判断の材料が無かった。／締切の約 2 時間前から 2 本を出したので、時間との勝負だった。／計画の聞き取りに自分で答える時間を取れず、AI に仮に答えさせた。／提出の直前に、欄の字数の上限（255 字）で保存が止まった。／動画の投稿用のアカウントを切り替えるなど、自分の手が要る所が最後に重なった。

#### Accomplishments that we're proud of

- Without writing code, I got both projects submitted before the deadline.
- Both projects have a page judges can try without an account, and tests that check how they work.
- I did not hide the parts I left to AI; I wrote them in the submission text and the planning documents.

Original (Japanese): コードを書かずに、2 本を締切の前に出しきった。／2 本とも、審査員がアカウントなしで触れる頁と、動きを確かめる試験が付いている。／AI に任せた所を隠さず、提出の本文と計画の文書に書いた。

#### What we learned

- If I keep the decisions and the final buttons for myself and split the building work across several AIs, something takes shape even in a short time.
- I should have finished the steps that need my own hands, such as registration, accounts and publishing, first.
- Answering the planning interview at length myself is what makes a project new.
- Next time I want to start earlier and answer the interview myself.

Original (Japanese): 決めることと最後のボタンは自分、作る作業は複数の AI に分けると、短い時間でも形になる。／登録・アカウント・公開など自分の手が要る段は、先に済ませておくべきだった。／計画の聞き取りに自分で長く答えることが、作品の新しさになる。／次はもっと早く始めて、聞き取りに自分で答えたい。

## License

MIT. See `LICENSE`.
