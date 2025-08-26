US Bikeshare Data Analysis Project
----------------------------------

## Project Overview
This project analyzes bikeshare data from three major US cities: Chicago, New York City, and Washington. The program provides statistics on travel patterns, popular stations, trip durations, and user demographics.

## Files Included
1. bikeshare.py - Main Python script
2. chicago.csv - Dataset for Chicago
3. new_york_city.csv - Dataset for New York City
4. washington.csv - Dataset for Washington
5. README.txt - This file

## How to Run the Program
1. Ensure you have Python installed on your computer
2. Place all files in the same folder
3. Open your command prompt or terminal
4. Navigate to the folder containing the files
5. Run the command: python bikeshare.py
6. Follow the on-screen prompts

## Program Features
The program allows you to:
- Select which city's data to analyze
- Filter data by month (January to June)
- Filter data by day of the week
- View statistics on:
  * Most common times of travel
  * Most popular stations
  * Trip duration information
  * User demographics

## Data Sources
The data was provided by Motivate, a bikeshare company that operates in multiple cities across the United States.

## Challenges Faced During Development

As a fresher, I encountered several challenges while working on this project:

1. **Understanding Pandas**: This was my first time working with the Pandas library. It took time to learn how to filter DataFrames and extract specific information.

2. **Date/Time Manipulation**: Converting datetime objects and extracting specific components (month, day, hour) was initially confusing.

3. **Handling Missing Data**: I learned that Washington's dataset doesn't have gender and birth year information, so I had to add conditional checks.

4. **User Input Validation**: Making sure the program doesn't crash when users enter unexpected inputs required careful testing.

5. **Code Organization**: Structuring the code into functions that each handle a specific task was a new concept for me.

## Learning Outcomes

Through this project, I've gained:

1. Experience with data analysis using Python and Pandas
2. Understanding of how to work with real-world datasets
3. Skills in handling datetime objects in Python
4. Practice with conditional statements and error handling
5. Experience in creating interactive terminal applications
6. Knowledge of version control and documentation practices

## Future Improvements

If I had more time, I would:

1. Add visualization capabilities using matplotlib
2. Implement more advanced statistical analysis
3. Create a web interface for the application
4. Add functionality to handle larger datasets
5. Implement database connectivity for better data management

## Contact Information
Created by: GOUNDLA SHIVA SHANKAR
Email: shankuu786@gmail.com
Date: 25 AUG 2025

This project was completed as part of the Udacity Programming for Data Science Nanodegree.