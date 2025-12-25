# Review scraper – Pulse assignment 4

This small script is for the Pulse coding task. It collects product reviews and saves them in a JSON file so that they can be analysed later. [file:1]

## What the script does

- Takes a company name, a start date, an end date, and a source name from the command line.
- Depending on the source, it calls a function that knows how to talk to that website.
- Builds a list of reviews with:
  - title
  - descriptionreview (full review text)
  - date
  - a few extra fields like rating and reviewer name.
- Writes everything to `<company>_<source>_reviews.json`. [file:1]

## How to run it

From the project folder, activate the virtual environment and then run:

```bash
python review_scraper.py "<company>" <start_date> <end_date> <source>
