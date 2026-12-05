## The Inversion of the International NBA Pipeline 

This project analyzes international players in NBA from 1996-97 to 2026-27 seasons. Using Python and Pandas, the notebook processes roster data to find trends in the number of players coming to the league via NCAA versus directly from overseas. Additionally, the analysis looks into the historical data on the number of international players joining the league through draft versus undrafted players.

## Context

In 2021, by allowing athletes to profit from their personal brand (Name, Image, and Likeness, or NIL), giving transfers the freedom to play immediately, and removing barriers for overseas players with professional backgrounds, the NCAA fundamentally redefined college sports.

## Project Overview

The analysis processes primary datasets containing all the international players that saw action in each NBA season since 1996-97. We look for composition shifts and year-over-year changes:

- * **College vs. Non-College Analysis**:

Evaluates player background by identifying whether a recorded `COLLEGE` entry is present versus missing (`NaN`), calculating seasonal counts/percentage shares

- * **Draft Status Analysis**:

Evaluates player background by tracking drafted versus undrafted player seasonal counts/percentage shares

## Finding:

In 2021, the same year NIL was introduced, international players entering the league via the NCAA outnumbered those arriving directly from overseas—an inverted ratio that has since become the league's new standard. 

## Datasets Required

To run this notebook, ensure the following CSV files are in the same directory:

* `2026-27.csv` (source here and below: https://www.nba.com/stats/players/bio?dir=A&sort=COUNTRY)
* `2025-26.csv`
* `2024-25.csv`
* `2023-24.csv`
* `2022-23.csv`
* `2021-22.csv`
* `2020-21.csv`
* `2019-20.csv`
* `2018-19.csv`
* `2017-18.csv`
* `2016-17.csv`
* `2015-16.csv`
* `2014-15.csv`
* `2013-14.csv`
* `2012-13.csv`
* `2011-12.csv`
* `2010-11.csv`
* `2009-10.csv`
* `2008-09.csv`
* `2007-08.csv`
* `2006-07.csv`
* `2005-06.csv`
* `2004-05.csv`
* `2003-04.csv`
* `2002-03.csv`
* `2001-02.csv`
* `2000-01.csv`
* `1999-00.csv`
* `1998-99.csv`
* `1997-98.csv`
* `1996-97.csv`
___

*Note: The script also exports processed data into csv files for visualization tools like Datawrapper.

## Running the analysis yourself

You can run the analysis yourself. To do so, you'll need the following installed on your computer:

* **Python 3.11+**
* **Pandas** (Data manipulation, aggregation, and merging)

## Licensing
All code in this repository is available under the MIT License. The data file in the output/ directory is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

## Feedback / Questions?
simon.galkevich36@journalism.cuny.edu
