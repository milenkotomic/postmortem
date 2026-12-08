# The postmortem page

One self-contained HTML file, rendered from the Markdown file and saved next
to it with the same name and `.html`. The Markdown stays the source: never
edit the page by hand, change the Markdown and render again.

Everything is inline: the CSS in a `<style>` block, copied verbatim from
`references/page.css` (read it, do not rewrite or trim it), no CDN, no web fonts, no
scripts, no images from the network. An incident write-up is often
confidential, so the page carries this in the head and must work with it:

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'none'; style-src 'unsafe-inline'; img-src data:">
```

That policy blocks scripts on purpose: the page is static. Every piece of
text that came from the evidence (chat lines, log lines, alert text, service
names) is HTML-escaped before it goes into the page, and the redaction rule
applies to the page exactly as to the Markdown.

## Structure

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="...">
  <title>Postmortem: {{what happened}}</title>
  <style>/* the whole of references/page.css */</style>
</head>
<body>
  <div class="strip">
    <span class="mark"><b>$</b>mt.c<span class="cursor"></span></span>
    <span>postmortem</span><span class="sep">/</span>
    <span class="keep">{{project}}</span><span class="sep">/</span>
    <span>{{incident date}}</span>
  </div>
  <main>
    <header>…</header>
    <section id="summary">…</section>
    <section id="open-questions">…</section>
    <section id="impact">…</section>
    <section id="timeline">…</section>
    <section id="cause">…</section>
    <section id="detection">…</section>
    <section id="went-well">…</section>
    <section id="lucky">…</section>
    <section id="actions">…</section>
    <section id="changes">…</section>
  </main>
  <footer>observed lines cite their source // inferred and unknown lines are marked</footer>
</body>
</html>
```

Set `lang` to the language of the document. The page has the same content as
the Markdown, in the same words: it adds no claim and drops none. Only the
order differs in one place, the open questions move up.

## Header

The title, then one line of facts: a status badge (`Draft` or `Reviewed`),
the incident date, the timezone, the severity or "not stated", and the
sources. Under it a row of three figures: time to detect, time to mitigate,
total impact. A figure that could not be computed shows "unknown", never a
dash or a zero. Under each figure, in small text, the two times it runs
between and any note the Markdown gives. The durations line is not repeated
under the timeline. When the facts do not fit one line, wrap them and put
the sources on a line of their own.

## Open questions

The Markdown's Open questions section, moved up: right after the summary, a
box in the accent tint with every open question and who or what could answer
it. It is the part a reviewer can act on, so it comes before the detail, and
it does not appear again at the bottom. `Unknown` lines inside other
sections stay where they are. If there are no open questions, leave the box
out.

## Labels

`Observed`, `Inferred` and `Unknown` are shown as small tags at the start of
their line, always with the word written out. Colour helps and never carries
the meaning alone: observed is neutral, inferred is amber, unknown is an
outlined tag. A source in a trailing parenthesis is set in a quieter colour;
do not cut a sentence apart to separate reasoning that is woven into it.
Backticked text becomes `<code>`.

## Timeline

A vertical list, one entry per event: the time in a monospace column on the
left ("time unknown" in the quieter colour), the event, and the source in
small text under it. The five moments (trigger, impact started, detected,
mitigated, resolved) get a badge with the word, and the punctuation that
followed the bold word in the Markdown is dropped. An `Inferred` remark
inside a row keeps its tag, inline. A moment that has not happened
("not yet") is an entry with a dashed marker, in red when it is the
resolution, and without a source line.

When the `system-map` skill is in the session and the user accepted the
timeline offer, inline the SVG it writes under this list. The list stays:
it is the checked text, the picture is the overview.

## Cause

Trigger, cause and contributing factors as three groups with their headings,
in that order, each line with its tag. If the cause is not established, the
cause group is one warning-tinted line that says so, with the best lead
under it tagged `Inferred`.

## Actions

A table: number, action, type, answers, done when, owner. The type is a
badge with the word (`prevent`, `detect`, `mitigate`, `learn`, `cleanup`).
On a narrow screen each row becomes a card, with the column name before
each value (a `data-label` attribute shown through CSS, since there are no
scripts).

## Style

The look is fixed by `references/page.css`, which follows the Milenko Tomic
brand book: Cobalt on Paper, Inverted Ink in dark mode, Geist for text and
JetBrains Mono for times, names and labels, 1px Wire borders, 8px cards, 4px
badges, no gradients, no animation, sentence case in headings. Do not add
rules, inline `style` attributes or other colours: if something has no class
below, it is plain text.

To carry the skill to another brand, replace the two token blocks at the top
of `page.css` and the mark in the strip. Nothing else names a colour.

## Classes

The stylesheet only styles this markup, so use these names exactly.

| Where | Markup |
|---|---|
| Title | `<h1><span class="kicker">Postmortem</span>what happened</h1>` |
| Facts line | `<ul class="facts">` with one `<li><b>Status</b> …</li>` per fact; the status is `<span class="status">Draft</span>`, plus class `reviewed` when it is |
| Sources | `<p class="sources"><b>Sources</b> …</p>` |
| Figures | `<div class="figures">` with three `<div class="figure">`, each holding `.label`, `.value` (plus class `unknown` when it could not be computed) and `.note` |
| Labelled lines | `<ul class="claims">`, each `<li>` starting with `<span class="tag observed">Observed</span>`, `tag inferred` or `tag unknown`; a trailing source in `<span class="src">` |
| Group headings inside Cause | `<h3>` |
| Cause not established | `<p class="warn">` |
| Timeline | `<ol class="timeline">`, each `<li>` holding `<div class="time">` (plus class `quiet` for "time unknown" and "not yet"), an empty `<div class="rail">`, and `<div class="body">` with `<p class="event">` and `<p class="source">` |
| Key moment | class `moment` on the `<li>` and `<span class="badge">Detected</span>` at the start of the event |
| Not yet | class `notyet` on the `<li>` and `<span class="badge notyet">Resolved</span>` |
| system-map picture | `<div class="shape">` around the inlined SVG |
| Actions | a plain `<table>`; every `<td>` has `data-label` with its column name; number cell `class="num"`, owner cell `class="owner"`; the type is `<span class="type prevent">prevent</span>` with the type as second class |
| Change log | `<section id="changes">` with a `<ul>`, each date in `<span class="date">` |
