# Leap Year Tester

A small Python exercise: leap-year logic plus a month-length table, printed as a sentence ("30 days in September, April, June and November").

## Run

```bash
python3 LeapYearTester.py
```

The `leap_year(year)` function is the interesting part:

```python
def leap_year(year):
    if year % 100 == 0 and year % 400 != 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False
```

---

Free and open source. If it helped you, a ⭐ helps others find it - or support the work:

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/GetOutOfThatGarden)
