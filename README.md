# The Bahamas: Court of Appeal judgments

Judgments of the Court of Appeal of the Commonwealth of The Bahamas, as the court publishes them on
[courtofappeal.org.bs](https://www.courtofappeal.org.bs/judgments.php): one Markdown file per judgment under
`court-of-appeal/<year>/<case number>-<parties>.md`, one commit per judgment dated 12:00 America/Nassau on the
judgment day (`In-force:`; `In-force-basis:` says where the day comes from).

- Text: the court's own PDF text layer, page breaks as blank lines; no OCR. PDFs without a text layer are listed in
  `data/held.csv`.
- Protected cases are left out (`data/excluded.csv`): matters naming minors or children, custody, adoption,
  matrimonial or family proceedings, and judgments whose first pages concern sexual offences.
- `data/sources.csv` maps each file to the court's page and PDF.

The court's footer reads "Copyright Court of Appeal of the Commonwealth of The Bahamas, All Rights Reserved". This
repository is published for free, non-commercial public access. Lexifina's own arrangement (commit messages, tables) is CC0 1.0.
