# Linters
"A Linter is an automated tool that runs on static code to find formatting discrepancies, non-adherence to coding standards and conventions, and find logical errors in your program." (Tapas Pal, 2022)

## Research
In an article of Codeguru they write about the top 5 JavaScript linting tools:
1. JSLint
2. ESLint
3. JSHint
4. JSCS JavaScript Linter
5. Standard JS

They don't really tell why this is the top 5 so I continued my research for each of those.

### JSLint
"JSLint is considered by some to be the first JavaScript syntax checker. It has since inspired various other tools." (Wikipedia, 2022) But I couldn't really find what is so special about JSLint.

### ESLint
ESlint can find issues, automatically fix them and you can costumize their rules just like you want to. "Customize ESLint to work exactly the way you need it for your project." (ESLint, 2023). You can download it as an extention in VSCode or install it in the terminal by using this code:

<pre><code>npm init @eslint/config</code></pre>

### JSHint
I fount the website https://jshint.com/ where you can just input your code and they will check it for you. I found that there is an online version but also an command line version. You van install it via npm the following way:

<pre><code>npm i jshint</code></pre>

### JSCS JavaScript Linter
When I looked for information about JSCS I found that they merged with ESLint. "JSCS has built-in presets to check your code against. Or you can create your own and share them as npm packages." (JSCS, 2023)

### Standard JS
Standard JS says it saves you time i 3 ways:
- No confuguration. You don't have to manage any files.
- It automatically formats code. You just have to run <pre><code>--fix</code></pre>
- It catches style issues and programmer errors early
(StandardJS, 2023)

<pre><code>npm install standard --global</code></pre>


## Implementation
The research didn't make me any wiser, but in the lessons we talked about ESLint and in my research their documention seemed the most up to date, so I decided to try is out. I installed it as an extention in my VS Code and used the Github standard. It helps me a lot with coding concistent. 

For formatting I was already using the VS Code extention: "Prettier". This makes my literally prettier. It makes sure evetything is on the right line and with the right amount of spaces. So your code is more readable. It also works for a lot of programming languages.

<img width="1094" alt="languages" src="https://user-images.githubusercontent.com/112495196/224729308-010dd5af-d147-49e4-8b4d-0335cc744653.png">

source: 
- https://www.codeguru.com/tools/the-top-five-javascript-linting-tools/#:~:text=A%20Linter%20is%20an%20automated,logical%20errors%20in%20your%20program.
- https://en.wikipedia.org/wiki/JSLint
- https://eslint.org/
- https://jshint.com/
- https://jshint.com/about/
- https://www.npmjs.com/package/jshint
- https://jscs-dev.github.io/
- https://standardjs.com/
- https://prettier.io/