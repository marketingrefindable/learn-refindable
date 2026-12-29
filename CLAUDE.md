# learn.refindable.com

Static HTML site on GitHub Pages. Each client has its own folder (`dermalux-documentation/`, `solarus-documentation/`, ...). There is no build step. Merging to `main` publishes the live site for every client.

## How to work here

- People asking for edits may not be technical. Reply in the language they write in, in plain words, and say what will change on the page.
- Edit only the client folder you were asked about. Never touch another client's folder, `CNAME`, `robots.txt` or the root `index.html` unless asked.
- Never push directly to `main`. Work on a branch and open a pull request. Then summarise the change in plain words and ask "Do you want me to publish it?". If the person says yes, merge the pull request yourself (`gh api -X PUT repos/marketingrefindable/learn-refindable/pulls/NUMBER/merge -f merge_method=squash`) and confirm it is merged. If the merge is refused, give them the pull request link and tell them to click Merge pull request.
- Change only what was asked. Keep the existing layout, colours, fonts and CSS classes. No redesigns and no rewriting of nearby text.
- Don't invent HubSpot steps, names, stages or numbers. If something is missing, ask.
- This repository is public. No passwords, tokens, customer data or internal notes, in files or commit messages.
- Before finishing: check that tags are balanced, every `href="#..."` has a matching `id`, and every `img/...` file exists with that exact name (case matters). Then list the changes by section.

## Dermalux Learning Hub

- File: `dermalux-documentation/index.html`. Images: `dermalux-documentation/img/`.
- Live: https://learn.refindable.com/dermalux-documentation/
- Readers: the Dermalux sales team. Page text is always in UK English, short and direct, even if the request comes in another language.

Copy the closest existing block instead of writing new markup:

| Need | Block |
|---|---|
| Section heading | `<div class="sh" id="..."><div class="nm">IV</div><h2>...</h2></div><div class="sl"></div>` |
| Subsection | `<div class="ss"><h3>...</h3><p class="desc">...</p></div>` |
| Numbered step | `<div class="st">` with `st-h`, `st-n`, `st-t`, `st-b` |
| Table | `<div class="tbl-wrap"><table class="tbl">` |
| Screenshot | `<figure class="shot">` with `img`, `alt`, `loading="lazy"` and `figcaption` |
| "Not live yet" note | `<div class="co co-p"><div class="tg">Not live yet</div>...</div>` |
| Common mistakes | `<div class="co co-r">` |
| Video | see below |

### Videos

Turn the Loom share link into an embed link: `loom.com/share/ID` becomes `loom.com/embed/ID`. Drop anything after `?`.

```html
<div class="video-embed"><iframe src="https://www.loom.com/embed/ID" allowfullscreen loading="lazy" title="Video title"></iframe></div>
```

Place it right after the `ss` block of its topic. Loom may be blocked from a cloud session; don't try to open the video. Ask which section it belongs to if it isn't clear.

### When something goes live

Remove its "Not live yet" note and put the real steps or video in its place. If the note covers several things, remove only the part that is live. Then search the page for other mentions of the same thing (the flowchart, the stages table, the glossary) and point out any that no longer match.

### Adding, removing or renaming a section

Update all of these together: the section heading, the table of contents (`toc`), the top menu (`nl`), the Roman numerals, and any text that mentions a section by number ("section III").

### Screenshots

They need to be in `dermalux-documentation/img/`. If an image attached in the chat isn't available as a file, ask the person to upload it on GitHub: open that folder, Add file > Upload files. Warn them if a screenshot shows real customer data.

### Every edit

Update the month in the footer ("Last updated ...").
