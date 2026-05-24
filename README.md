# CodeBot — CodSoft Rule-Based Chatbot

A simple chatbot built with vanilla JavaScript using **if-else logic and regex pattern matching**.

## Features
- Pattern-matched responses via regular expressions
- Dynamic responses (time, math evaluation)
- Random response selection from pools
- Fallback for unrecognized inputs

## Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- No external libraries required

## How to Run
Open `index.html` in any browser. That's it!

## How it works
Each rule has an array of `patterns` (regex) and `responses`.
The engine loops through rules, tests each pattern against user input,
and returns a random matching response. If nothing matches, a fallback fires.

## Project Structure
```
codsoft-chatbot/
├── index.html
├── chatbot.js
├── style.css
└── README.md
```