# Methodology

**Author: Josh Sullivan**

## Data Sources

- I used a CSV file named cars.csv for my investigation.
- The dataset contains information about 32 different vehicles, including horsepower, engine displacement, number of cylinders, and miles per gallon (MPG).
- Original dataset download link: https://gist.github.com/seankross/a412dfbd88b3db70b74b
  
## Data Preparation/Cleaning

- I loaded the CSV file into my Jupyter Notebook using Python.
- I converted the lines of the CSV file from strings into lists.
- I used a conditional statement to identify vehicles that get more than 20 miles per gallon.
- I used Pandas to organize the data and analyze the mpg, hp, cyl, and disp columns.
- I grouped vehicles by their number of cylinders and calculated the average MPG for each group.
- I kept the original dataset unchanged.
- I used Matplotlib to create three visualizations and saved them as PNG files.

## Assumptions

- I assumed that the information provided in the dataset was accurate.
- I treated higher MPG values as an indication of better fuel efficiency.
- I assumed that horsepower and engine displacement were measured consistently across the vehicles.
- I treated each vehicle equally when calculating average MPG.

## Limitations

- The dataset only contains 32 vehicles, which is a relatively small sample.
- The dataset contains older vehicles and may not accurately represent modern automotive technology.
- Other factors, such as vehicle weight, driving habits, and road conditions, can affect fuel efficiency.
- The graphs show relationships between vehicle characteristics and fuel efficiency, but they do not prove causation.
- The results cannot necessarily be applied to every vehicle on the market today.
