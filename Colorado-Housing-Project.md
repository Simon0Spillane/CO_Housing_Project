# Colorado Housing Project

This project takes data from each of Colorado’s 64 counties and looks at how home prices and age relate to whether people own or rent their housing across Colorado from 2010 to 2024. I chose these dates largely because the initial dataset for my project was from the Census Bureau, where they have either one-year or five-year datasets. I chose to use the five year data because it had more information on smaller counties compared to the one year which covers the large ones. The idea was that I would get a much clearer understanding across the state using the five-year data.

The main questions I had for this project were: *How do home prices relate to owning vs renting?* and *How does home ownership relate to age?* I had two initial assumptions; the first was that if home prices rose they would push more people into renting vs. owning their house. We are always hearing people complain how much less likely they are to purchase a home, and I wanted to know if that was accurate to reality in Colorado. The second assumption was that counties with older populations would have higher ownership. I wanted to look at specific age ranges, but that proved a little too challenging for me on this project. So I went with an average age table instead.

As I began to explore this data, I discovered that the average home prices in Colorado more than doubled from 2010 to 2024. This data was taken from Zillow.

![Average Colorado home value, Zillow](images/zillow-avg-home-value.png)

This reinforced my assumption that housing prices were going to be a serious issue for Coloradans and the increased costs might have led to an increase in renters.

To answer this question, I combined data from 4 different sources into two dataframes. One dataframe contained three 5-year averages for the same data. These ranges were: 2010-2014, 2015-2019, and 2020-2024. The other dataframe took the difference between the first 5-year group and the third to see if there were any trends between 2010-2014 and 2020-2024.

I think it's important to talk a little about the data cleaning here. I used the Census data as my base, but I needed to make the other datasets fit into the five year framework that the Census used. Here is a table of the data sources:

| Source | Data | Format |
|---|---|---|
| Census ACS 5-Year | Owner/Renter by county 2010-2024 | Census API |
| Zillow ZHVI | Monthly home value by county 2000-2026 | CSV |
| Colorado State Demography Office | Average age by county 1990-2075; Population by county 2000-2026 | CSV |
| NIH HDPulse | Income by county, 2020–2024 | CSV |

As you can see, some of the data above extends both before and after the years covered in the census. So I needed to trim each of these dataframes to fit my Census data. To accomplish this, I used a regex filter like the one below to filter the columns for each dataframe into year based buckets that held the average for those rows. The regex matches the year and the `mean(axis=1)` averages the values per county over a 5 year period.

```python
co_5yr_pop["2010-2014"] = co_pop_forecast.filter(regex=r"201[0-4]").mean(axis=1)
co_5yr_pop["2015-2019"] = co_pop_forecast.filter(regex=r"201[5-9]").mean(axis=1)
co_5yr_pop["2020-2024"] = co_pop_forecast.filter(regex=r"202[0-4]").mean(axis=1)
```

These were then melted into a single dataframe that matched my census one. It took me a good bit of googling to get this to work, but the result was very satisfying. Using this process, I was able to create a single dataframe for all of the data in the table above, covering three 5 year buckets. My ultimate goal for the data cleaning was to get all of my data into a single frame.

On top of keeping all my data in a single dataframe, since I was dealing with geographical data, I wanted to use Altair maps. To do that, I also needed to make sure I matched the correct county codes to each line of data. This entailed creating unique solutions for each dataset to create the 8### format that Altair uses for the state of Colorado. This allowed me to make interactive maps in my notebook like the one below.

![Percent change in home ownership by county](images/ownership-change-map.png)

This shows the percent change in home ownership between the 2010 data and the 2020 data. While I don’t think the maps in my notebook are great at visualizing my data for presentation, they did allow me to better explore the data in a visual format. Plus, maps are cool.

Ok, so once I had finished cleaning and organizing my data into two dataframes: the three bucket dataframe and the comparison dataframe, I was ready to start visualizing my data. I started by looking at the value of homes over time:

![Histogram of average home values by period](images/home-value-histogram.png)

This histogram shows the average value of homes within each of the three buckets. Each color represents a range of years and none of the columns overlap so you can see how the average price increases over time. The biggest outlier is the enormous jump from 1.25M on the high end of 2019 to almost 2M in 2024. I do think this visualization is a little confusing, but it does show that each year the bucket's range increased in average value, which tracks with the overall Zillow price data.

Next, I wanted to see how the massive increase in home values changed the number of renters vs. homeowners. So I looked at the total number of each for each bucket.

![Owners vs renters by period](images/owners-vs-renters.png)

This showed me that the ratio of renters to homeowners stayed remarkably steady during a massive increase in home values over almost 15 years. You can see that there is even a slight increase in the rate of homeownership while the rental growth seems steady. One disadvantage of my five year format is that you can’t see more nuanced trends, but I think this is one of the strongest visualizations for the relationship between home value and renting. This was the opposite of my hypothesis that an increase in average home value leads to more renters. It's possible there are other reasons for this like more kids are living at home before moving out. Or people might be leaving the state if the homes are too expensive. I would need more data to test those ideas.

Next, I wanted to look at age in Colorado. So I started by creating a look at average age over time. You can see below that the average age in Colorado is climbing at a steady pace. Over the last 15 years, the population has gained about +3 years on average.

![Average age in Colorado over time](images/average-age-over-time.png)

This made me wonder whether the aging population was behind the overall rise in homeownership across counties. To test that theory, I checked the relationship between the share of households that own and the average age of the population for each county. Each year range has its own color.

![Ownership share vs average age by county](images/ownership-vs-age.png)

I think this gives a strong indication that there is a strong relationship between age and homeownership, which makes sense as people who are older have more time and money to invest in a home. Older counties had much higher ownership rates in every window. The last 15 years have also made houses look like a smart investment, I think the relationship between homeownership and renting makes more sense. It’s also possible that Colorado is an especially old state on average. I didn’t check that, but it is worth following up on the national average for state age vs % ownership to see if the trend is the same across the U.S. If Colorado is younger or older it could be an interesting comparison. I also checked the population change per county to see if that had any effect:

![Change in age vs change in ownership by county](images/age-change-vs-ownership-change.png)

However, this showed a surprisingly flat line. Counties that aged faster between 2010 and 2024 didn't gain more homeowners. So I think the data shows that age is linked to ownership, not that necessarily that Colorado’s average age is the cause.

It’s possible that people are simply investing in a location and not leaving. If you look closer at the Owner/Renter map above, the rural counties, especially in the southeastern part of the state, saw less homeownership, which might mean people are just moving into more densely populated counties. This could account for the smaller rural counties having larger renter growth when compared to the larger cities.

If I were going to continue exploring this data, I would want to see if there was a relationship between interest rates and homeownership. Seeing as the 2020-24 dataset contains the lower interest rates during COVID-19, I think there might be a decrease in the next 5-year dataset. Unfortunately, the Census hasn't released that yet. So if I wanted to continue with this data, I would need to either clean up the 1-year ACS from the Census or find other sources that cover more Colorado counties. For this project, I only found the last four years of income data, so it would also be a good extension to see how average income changed over the period and compare that to homeownership.

Some of the stand out data from this project were the growth in home prices for resort communities during the last 15 years. I think it would be interesting to look more into what kind of property development is happening in those areas. Is there less room for growth, and is that pushing prices up? Or are people building more expensive houses that push the average value up? I’m sure there are plenty of natural extensions of this data, probably even some in what I collected, but this was challenging enough for me at this point. Maybe I’ll come back to explore further later.

This was converted to markdown using Claude(Anthropic)
