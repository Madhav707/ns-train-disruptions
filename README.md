# Dutch Train Disruptions in 2025

I take the train a lot in the Netherlands, so I wanted to see what the data says about disruptions:
what causes them, when they happen, and which lines are hit the most.

This is an exploratory analysis of all 6,674 train disruptions recorded in 2025.

## Questions

1. What causes the most disruptions?
2. At what time of day do disruptions start?
3. Which train lines are affected most?

## Findings

### 1. Broken-down trains are the biggest cause
![Top causes](images/top_causes.png)

Broken-down trains caused 2,424 disruptions, almost 5 times more than the next cause (signal failures).
About a third of all disruptions come from this single cause.

### 2. Disruptions peak in the morning rush
![Disruptions by hour](images/disruptions_by_hour.png)

The peak is at 7:00. During the day the number stays fairly stable, and there are very few at night,
when hardly any trains run.

### 3. Lines around Schiphol are affected most
![Top lines](images/top_lines.png)

Schiphol Airport appears in 5 of the 10 most affected lines, and most of the top lines are in the Randstad.

## Data cleaning

- Converted `start_time` and `end_time` from text to dates
- Removed 2 disruptions without a duration
- Split disruptions that affect several lines, so each line is counted separately

## Tools

Python, pandas, Matplotlib, Jupyter

## How to run

1. Clone this repo
2. Install the packages: `pip install -r requirements.txt`
3. Download `disruptions-2025.csv` from [Rijden de Treinen](https://www.rijdendetreinen.nl/en/open-data/disruptions) and put it in the `data/` folder
4. Open `analysis.ipynb` and run all cells

## Next steps

- Compare causes by how long they last, not only how often they happen
- Look at trends over multiple years
- Build an interactive dashboard

## Data source

Data from [Rijden de Treinen](https://www.rijdendetreinen.nl/en/open-data/disruptions), licensed under CC BY 4.0.
