# Usage

The README covers the basics. This page collects the
longer examples and the notes that did not fit up front.

## Basic

```bash
python crawler.py https://example.com/blog --pages 5 --out data.csv
```

## Notes

- Retries with exponential backoff
- Exports tidy CSV ready for pandas
