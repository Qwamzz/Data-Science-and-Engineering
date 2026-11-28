# Data Science and Engineering

Data analysis projects that turn raw datasets into clear findings, using Python
for cleaning, exploration and visualisation.

| Project | Dataset | Questions answered |
|---|---|---|
| [Amazon Bestselling Books Analysis](Amazon%20Bestselling%20Books%20Analysis) | Amazon's top 50 bestselling books each year, 2009 to 2019 | Which genres, authors, prices and ratings make a bestseller, and how this changed over time |

## Amazon Bestselling Books Analysis

I cleaned the dataset by renaming columns and fixing inconsistent spellings of
author names, then explored it from several angles:

- **Genre:** non-fiction outsold fiction in every year from 2009 to 2019. Of the
  351 unique books, 54.4% are non-fiction and 45.6% are fiction.
- **Authors:** the top 10 authors by number of appearances in the yearly top 50,
  with their unique titles and total reviews. Jeff Kinney leads with 12
  appearances.
- **Trends:** year by year charts of genre share, ratings and reviews.

**Tools:** Python, NumPy, pandas, Matplotlib and seaborn in Jupyter / Google Colab.

## Running the notebooks

Open a notebook with the **Open in Colab** badge at its top, or run it locally:

```bash
git clone https://github.com/Qwamzz/Data-Science-and-Engineering.git
cd "Data-Science-and-Engineering/Amazon Bestselling Books Analysis"
unzip amazon.zip
jupyter notebook Amazon_Bestselling_Books_Analysis.ipynb
```
