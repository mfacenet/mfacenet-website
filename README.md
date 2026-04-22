# mface.net

Static single-page site — a fake Linux terminal you drive from the browser. Zero build step; deploy the folder as-is to GitHub Pages, an S3 bucket behind CloudFront, Netlify, Cloudflare Pages, or `python -m http.server`.

## Local

```sh
# any static server that serves from repo root works
python3 -m http.server 8000
# then: http://localhost:8000
```

`file://` won't work — `fetch('facts.json')` needs HTTP.

## Edit the content

All prose lives in `facts.json` — `about`, `projects`, `now`, `uses`, `contact`, `motd`, `secret`, `fortunes`. Edit, save, reload. No rebuild.

## Structure

```
index.html         bootstraps React + Babel, loads facts.json, mounts <TerminalSite />
facts.json         content: edit this
src/
  palette.jsx      colors + monospace stack
  content.jsx      maps facts.json → command output (banner/help/about/projects/…)
  games.jsx        sl, snake, hangman, cowsay, fortune
  pane.jsx         one terminal pane: history, tab-complete, ^L, ^C, prompt
  shell.jsx        window chrome, boot sequence, tmux split-panes + status bar, konami
```

Babel transpiles JSX in the browser — fine for a personal site. If you ever want faster first paint, drop a Vite/esbuild build in front with no code changes.

## Deploy

**GitHub Pages** — push to a repo, Settings → Pages → Deploy from branch → `main` / root.

**S3** — `aws s3 sync . s3://your-bucket --exclude ".git/*" --exclude "README.md"`, enable static website hosting, point the bucket at `index.html`.

**Netlify / Cloudflare Pages** — connect the repo, no build command, publish directory `/`.

## Commands (in the terminal)

`help`, `about`, `projects`, `now`, `uses`, `contact`, `ls [-a] [path]`, `cat <file>`, `cd`, `pwd`, `whoami`, `date`, `echo`, `clear`, `banner`, `motd`, `fortune`, `cowsay <text>`, `sl`, `snake`, `hangman`, `sudo <cmd>`, `rm -rf /`, `exit`. `↑/↓` history, `Tab` complete, `^L` clear, `^C` cancel. Konami code = cheat badge. `ls -a` + `cat .secret` for the easter egg.
