# Directory Lister

A web application that lets you browse the files under a chosen "logical root" directory from a browser.

## 📚 About

CS2003 (Internet and the Web), practical Web2, University of St Andrews, 2020. Solo project.

## 🎯 What it does

* Lists files and directories with their type, size and access, modification, change and birth times.
* Search: typing in the search field finds matching names in the current directory and everything below it, showing each result's location; `x` returns to the directory view.
* Sort by any column by clicking its header (size and dates sort by value; the "Parent Directory" row stays on top).
* Hide or show columns with the checkboxes in the bottom drawer (opened with the `v` button).
* Select rows with the mouse or keyboard: arrow keys or `j`/`k` move, Enter, right arrow or `l` opens a directory, left arrow or `h` goes to the parent. You cannot go above the root.
* Light and dark theme toggle.

## 🧠 How it works

* `dir_list_server.js` is an Express server that serves `src/` statically, answers `/` with `index.html` and every unknown route with `404.html`.
* The client talks to a single `POST /api` route using the Fetch API. The server keeps no per-user state, so the client sends its current directory with each request, which lets several clients browse at once.
* Requests are either `dirinfo` (list a directory) or `search` (recursive name search). File details come from `support/lib.js` (supplied by the module, lightly modified).
* `src/script.js` builds the table with DOM calls and handles keys, sorting, column hiding and theme changes.

## 🏗️ Run it

```bash
npm install express@4.17.1     # the version in package-lock.json; Express 5 rejects the server's "*" route
node dir_list_server.js test1Dir
```

The server listens on the port given by your user id (`process.getuid()`), so on a single-user machine open `http://localhost:<uid>` (`id -u` prints it). `test1Dir` is a sample tree included in the repository. The repo has a lockfile but no `package.json`, so `npm ci` does not work. I checked that the server starts and answers a directory request this way. The report also describes deployment on the university host servers.

## 📄 Report

[Web2 - Directory Lister.pdf](./Web2%20-%20Directory%20Lister.pdf) includes screenshots of both themes, search, sorting, column hiding and multiple clients.
