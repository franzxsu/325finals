# BUILDR.JS

Click a program together instead of typing it. You pick a statement, fill in the blanks, and the code appears below. It knows the statements from the grammar of the language, written in EBNF.

Term project for CS 325 by Team Abella. Written by hand in May 2024, without AI.

![Building a small Ruby program: three statements on the left, the blanks of an if statement on the right, the finished code below](docs/buildr.png)

## What works

- **Ruby, Julia and R.** Each has its own grammar file in `EBNF/`. The menu of statements is read from that file, so a new rule there shows up in the app by itself.
- **Program Canvas:** add statements, change them, delete them.
- **Structure builder:** fills the blanks (`<condition>`, `<expression>` and so on) of the statement you clicked. This works for Ruby. For Julia and R it was never finished.
- The "download file" button doesn't do anything yet.

## Run it

You need [Python 3](https://www.python.org/downloads/), only for its little web server.

1. Download this repo and open a terminal in its folder.
2. Start the server:
   ```
   python -m http.server 8000
   ```
3. Open http://localhost:8000/index.html in your browser. Keep the `index.html` at the end, the app uses it to know which language you're in.

Then press **+ add statement**, pick a statement, click its row, fill in the blanks and press **save**.

## What is where

| | |
| --- | --- |
| `index.html`, `julia.html`, `r.html` | one page per language |
| `EBNF/` | the grammars |
| `assets/js/ebnf_parser.js` | reads a grammar and finds the rules in it |
| `assets/js/index.js` | the canvas, the structure builder and the output |

The page design is a Bootstrap dashboard template.
