# WHICH COUNTRIES MAKE THE BEST INSTANT NOODLES?

Authors: Angel Y & Ivy L

[View Our Data Story Report](https://mac-ds112-f26.github.io/ds112-project-group-16/)

Our report includes the complete data analysis, presentation video, and presentation slides.

## About

We both enjoy eating instant noodles.
Since there are so many brands and flavors from different countries, we wanted to find out which ones receive the highest ratings.

In this project, we explore how instant noodle ratings differ across countries and brands.
We also look at whether packaging styles are related to ratings.
Our main goal is to find patterns in the data and see if there are any results that we did not expect.

**Which countries have the highest-rated instant noodles, and what might explain the differences?**

We used data from The Ramen Rater.
It is a website that reviews instant noodle products from around the world.
The dataset was published through the TidyTuesday project on June 4, 2019.

The original dataset contains 3,180 reviews and six variables.
Before starting our analysis, we removed 14 reviews with missing star ratings.
We kept the 33 zero-star ratings because zero is a valid rating in this dataset.
After cleaning, we had 3,166 reviews.

Throughout the project, we compare ratings across countries and brands.
We also explore rating distributions and different packaging styles to see what patterns we can find.

## Software Requirements

- To run this project, you will need the following software:

  | Software | Required Version   |
  |----------|--------------------|
  | R        | \[4.6.1\] |
  | RStudio  | \[2026.10.0.233\] |
  | Quarto   | \[1.10.18\] |

We also use the following R packages for our analysis:

- `tidyverse`

- `ggplot2`

- `DataExplorer`

- `janitor`

- `gtsummary`

- `visdat`

- `maps`

- `mosaic`

These packages are used for reading and cleaning data.
We also use them to create visualizations and explore the dataset.

To install all required packages, run the following code in RStudio:

```         
install.packages(c(
  "tidyverse",
  "ggplot2",
  "DataExplorer",
  "janitor",
  "gtsummary",
  "visdat",
  "maps",
  "mosaic"
))
```

## How to Run the Project

Follow these steps to run the project on your computer:

1.  Download or clone this repository from GitHub.

2.  Install R and RStudio.

3.  Install Quarto on your computer.

4.  Open the project folder in RStudio.

5.  Make sure the dataset is saved in `data/raw/ramen_ratings.csv`.

6.  Install the required R packages using the installation command above.

7.  Open `index.qmd` in RStudio.

8.  Click **Render** to generate the HTML report.

You can also render the document using the Terminal: `quarto render index.qmd`

Make sure the dataset path in the code is correct before rendering the document.

## Expected Output

After running the code, you should get an HTML report with our data analysis and visualizations.

The report includes several main features:

**Country Comparisons**

A world map showing average instant noodle ratings across different countries.
We also compare average ratings with the number of reviews to see whether countries with more reviews always receive higher ratings.

**Rating Distributions**

Boxplots showing how instant noodle ratings are distributed across countries.
We also include an overall rating distribution to see how reviewers rate different products.

**Brand Comparisons**

A comparison of average ratings across the 15 most-reviewed brands.
We also look at brand ratings within Malaysia, Indonesia, Singapore, and Japan.

**Packaging Styles**

Charts showing which packaging styles are most common in the dataset.
We compare ratings across Pack, Bowl, Cup, and Tray.
We also look at the percentage of products that receive 4 stars or above.

**Packaging Styles Across Countries**

A comparison of packaging style ratings across Malaysia, Indonesia, Singapore, and Japan.
This helps us see whether different packaging styles show similar rating patterns across countries.

Together, these visualizations help us understand how instant noodle ratings vary across countries and brands.
They also show how packaging styles and review counts may relate to the ratings.

The final HTML report serves as the main data story for our project.

## Project Structure

The repository contains the following main files and folders:

``` text
ds112-project-group-16/
│
├── .github/                 # GitHub-related files
├── appx/
│   ├── case-study.qmd       # Case study
│   └── proposal.qmd         # Project proposal
│
├── assets/                  # Supporting assets
├── data/                    # Project datasets
├── docs/                    # Website documents
├── eda/                     # Individual exploratory data analysis
│   ├── eda-member1.qmd
│   ├── eda-member2.qmd
│   └── eda-member3.qmd
│
├── figures/                 # Project figures
├── Paleo/                   # Additional project files
├── renv/                    # R package environment
├── results/                 # Analysis results
├── site_libs/               # Website dependencies
├── style/                   # Website styling files
├── wa/                      # Project files
│
├── _quarto.yml              # Quarto website configuration
├── 404.qmd                  # Website error page
├── index.qmd                # Main data story
├── project.Rproj            # RStudio project file
├── renv.lock                # Package version information
├── .gitignore               # Files excluded from Git
└── README.md                # Project description and instructions
```
