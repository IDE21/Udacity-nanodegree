# US Bikeshare Data Explorer

An interactive command-line script that explores bikeshare trips in **Chicago, New York City and Washington**. Built in 2022 for the Udacity Nanodegree *Programming for Data Science with Python*.

## What it does

You pick a city and, if you like, filter by month (January to June), by day of the week, or both. The script then reports:

| Section | Statistics |
|---|---|
| Popular times | Most common month, day of the week and start hour |
| Stations | Most common start station, end station and start-to-end trip |
| Trip duration | Total and average travel time |
| Users | Counts by user type, and by gender and birth year where the city has them |

It can also show the raw trip rows five at a time.

## Run it

Put the three Udacity CSV files (`chicago.csv`, `new_york_city.csv`, `washington.csv`) next to the script. They are not in this repository.

```bash
pip install pandas numpy
python bikeshare.py
```

## Tools

Python · pandas · NumPy

## License

[MIT](LICENSE)
