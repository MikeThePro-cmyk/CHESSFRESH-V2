# ♞ FreshChess Learn

**Learn chess the fresh way.** Openings, gambits, tactics and puzzles you learn by doing. Follow the arrow, drag the piece, and watch the reply slide in. Then prove it with puzzles that have no arrows at all.

🔗 **Live demo:** https://claude.ai/artifact/8JLh3nh8CThZ7SAoiJCino

FreshChess Learn is a single, self-contained HTML file. It has no build step, no dependencies and no server. Open `index.html` in any modern browser and it runs.

---

## ✨ Features

### 🎓 Beginner course: 15 lessons
Start from zero, in four parts:
1. **Meet the pieces**: pawn, knight, bishop, rook, queen and king.
2. **The rules that matter**: capturing and piece values, getting out of check, castling, en passant.
3. **Your first checkmates**: Scholar's Mate, the back-rank mate, king and queen mate, the two-rook ladder.
4. **Starting a game**: the three opening principles.

### ♙ Openings: 46 lines + 46 variations
- **26 White openings**, from the Italian to the Catalan, plus attacking gambits.
- **20 Black defences**, including the Sicilian, French, Caro-Kann, Nimzo-Indian and Grünfeld.
- Every line runs to **move 25**: the book moves first, then a typical middlegame plan.
- Each opening has its **main variations** as separate lines.
- Every move comes with a short explanation.

### ✦ Tactics: 11 patterns
Forks, pins, skewers, discovered checks, plus mating patterns: the back-rank mate, smothered mate, Anastasia's mate and Boden's mate.

### ? Exercises: 18 puzzles
No arrows. Find the move yourself, sorted by difficulty: mate in 1, win material, mate in 2. Hint shows the piece first, then the arrow.

### !! Puzzles: 111 puzzles
- **34 famous moments** from World Championship and grandmaster games. Examples:
  - Fischer vs Spassky, 1972 World Championship, Game 6
  - Karpov vs Kasparov, 1985 World Championship, Game 16
  - Kasparov's Immortal, the Game of the Century
  - Botvinnik vs Capablanca, Torre vs Lasker (the windmill)
  - The Immortal Game, the Opera Game, the Saavedra position

  Every position was checked by replaying the complete game from move 1.
- **77 forced mates** (40 mates in 2, 37 mates in 3) taken from realistic middlegames. Each one was checked by an exact mate solver: there is exactly one winning first move, and no shorter mate.

### 🎬 Look and feel
- **Opening intro**: a 3D board plays a game. Then the camera pulls back into hundreds of thousands of games, and the word **FRESHCHESS** forms in chessboard colours. You can skip it, and it doesn't play when the device asks for reduced motion.
- **Living background**: the grid behind the page bends like a lens around the cursor and ripples when you click. It can be switched off with the **✦ Effects** button.
- **Hero demo**: each of the six pieces shows how it moves on an animated board.
- **Animated arrows** that draw once per move. Pieces slide between squares, and you can drag them or tap them.
- **Fit to screen**: lesson pages fill the window exactly, so you never need to scroll mid-lesson.
- **Progress tracking**: completed lessons are saved in your browser (`localStorage`). No account is needed.

---

## 🚀 Getting started

```bash
git clone https://github.com/<your-username>/freshchess-learn.git
cd freshchess-learn
open index.html        # macOS
# or: start index.html (Windows) / xdg-open index.html (Linux)
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Deploy to GitHub Pages
1. Push `index.html` to the repository's root.
2. Go to **Settings → Pages**, set the source to the `main` branch, folder `/ (root)`.
3. The site goes live at `https://<your-username>.github.io/freshchess-learn/`.

---

## 🧭 Pages

| Hash route | Page |
|---|---|
| `#home` | Homepage: hero, beginner course, section windows |
| `#beginner` | Beginner course |
| `#white-openings` | Openings for White |
| `#black-openings` | Defences for Black |
| `#tactics` | Tactical patterns |
| `#exercises` | Exercise gallery (each exercise opens at `#ex-<id>`) |
| `#puzzles` | Puzzle gallery (each puzzle opens at `#pz-<id>`) |

---

## 🛠 How it's built

Everything lives in one `index.html`:

- **A chess engine in plain JavaScript**: legal move generation, SAN notation, check and mate detection, and a small alpha-beta search.
- **Lesson data**: each lesson has a start position (FEN), its moves in SAN, a note for every move, and an intro.
- **The board**: a CSS grid, with original SVG pieces stored as `<symbol>`s. Arrows are SVG drawn over the board. Moves animate with a FLIP-style transition.
- **Canvas effects**: the intro (a hand-written 3D projection plus a mipmapped pattern for the field of boards) and the interactive background grid.
- **No frameworks, no external requests and no tracking.**

### Browser storage keys
| Key | Purpose |
|---|---|
| `freshchess-learn` | Completed lesson IDs |
| `freshchess-tab` | Last chosen coach tab (Moves or Explanations) |
| `freshchess-fx` | Background effects on/off |

---

## ♿ Accessibility
- Respects `prefers-reduced-motion`: the intro and background effects stay off.
- Keyboard: **Esc**, **Space** or **Enter** skips the intro.
- Buttons have visible labels, and the decorative canvases are hidden from screen readers.

---

## 📊 At a glance

| Section | Count |
|---|---|
| Beginner lessons | 15 |
| White openings | 26 (+23 variations) |
| Black openings | 20 (+23 variations) |
| Tactics | 11 |
| Exercises | 18 |
| Puzzles | 111 |
| **Total lessons** | **247** |

---

## 📝 Credits
- The famous games come from the historical record. Game moves are facts and are not copyrighted.
- The chess pieces, icons and artwork are original SVGs made for this project.
- Built with Claude.
