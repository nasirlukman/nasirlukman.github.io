---
layout: post
title: "Same Peat, Same Fires"
date: 2026-11-23 20:00:00
description: "Eleven years of VIIRS fire data show that Indonesian peat that has burned before is about six times more likely to burn again, and each fire adds to the risk."
tags: [peatland, fire, hotspots, viirs, firms, conservation, restoration, indonesia]
categories: ["Environment"]
og_image: /assets/img/og/post_20_burn_frequency.jpg
---

The 2015 fire season, during a strong El Niño, was one of the worst Indonesia has seen. Between June and October, about [2.6 million hectares burned](https://openknowledge.worldbank.org/entities/publication/391e19f4-18f7-56c2-8c28-bb89cc9e7d6f), much of it on peat. Eleven years later, fire is back in the news as [another El Niño](https://en.antaranews.com/news/424756/indonesia-detects-5019-wildfire-hotspots-amid-el-nio-threat) brings a long dry season, which made me wonder: does fire keep coming back to the same places? In this post I follow every fire on Indonesian peat from 2015 to 2026 and check how much of it fell on peat that had already burned before.

## Data and Method

I used active fire detections from the VIIRS sensor on the Suomi NPP satellite, from [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/) (375 m, 2015 to early November 2026), dropping low-confidence detections. I put the fire points on a ~550 m grid, together with a simplified peat map compiled from multiple sources.

2015 is simply the start of the record used in this analysis. From there, the fire history builds up year by year. For each year from 2016 onwards, every peat cell is in one of two groups: **previously burned**, if it had a fire in any earlier year since 2015, or **not burned since 2015**. Then I check which of the two groups burns that year. Figure 1 shows this for one example year, 2019, on a landscape in Jambi.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_20_method.webp" 
            class="img-fluid rounded" 
            alt="Four map panels of the same peat landscape in Jambi, Sumatra. Panel 1: the peat map in beige. Panel 2: dense clusters of small dark dots, one for each 2019 VIIRS fire detection. Panel 3: amber cells showing peat that burned in 2015 to 2018. Panel 4: the 2019 fire, with large dark red areas where it fell on previously burned peat and blue areas where it burned peat for the first time since 2015."
        %}
    </div>
</div>
<div class="caption">
    Figure 1. How the analysis works, with 2019 as the example year. The 2019 fire (2) is compared with the fire history up to 2018 (3): fire on previously burned peat is a re-burn (red), fire elsewhere is a first burn (blue) (4).
</div>

## Re-burn Rates

The short answer is yes: fire keeps coming back to peat that has burned before. Three results show it (Figure 2):

- **Burned peat is about six times more likely to burn in any given year.** On average, 8.4% of previously burned peat burned again each year, against 1.4% of peat that had not burned since 2015.
- **Each fire makes the next one more likely.** Peat with one earlier fire was 5 times more likely to burn than peat with none. With two earlier fires it was 10 times, and with four or more, 18 times.
- **The higher risk does not fade.** Whether the last fire was one year or six or more years ago, burned peat stayed 5–8 times more likely to burn than peat not burned since 2015.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_20_main_points.webp" 
            class="img-fluid rounded" 
            alt="Three charts. Left: two bars; on average 8.4 percent of previously burned peat burned each year, against 1.4 percent of peat not burned since 2015. Middle: bars of relative risk by number of earlier fire years; 5 times for one, 10 times for two, 13 times for three and 18 times for four or more. Right: a flat line of relative risk by years since the last fire, between 5 and 8 times for one to six or more years."
        %}
    </div>
</div>
<div class="caption">
    Figure 2. Left: average share of peat burning each year, 2016–2026. Middle and right: how many times more likely peat is to burn than peat not burned since 2015, by number of earlier fires and by years since the last fire. Both are adjusted for year: each year is compared only within itself, so dry and wet years are not mixed.
</div>

## Fire Over Time

Figure 3 (bottom) compares two numbers for each year: how much of the peat had already burned before (grey), and how much of that year's fire fell on that already-burned peat (red). If fire ignored history, the two lines would be close. They are not. In 2026, only 25% of the peat had burned before, but 74% of this year's fire fell on it. The gap has also grown over time: in 2016 the two numbers were close (17% and 24%), but since 2021 the fire share has stayed at 74–83%.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_20_timeline.webp" 
            class="img-fluid rounded" 
            alt="Two stacked charts by year from 2015 to 2026. Top: VIIRS fire detections on peat; 2015 is a tall amber bar at 274 thousand, then small bars except 2019 at 136 thousand, 2023 at 33 thousand and 2026 at 160 thousand, each split into dark red for fire on previously burned peat and blue for fire on peat not burned since 2015. From 2021 onwards most of each bar is red. Bottom: the share of fire on previously burned peat rises from 24 percent in 2016 to around 75 to 83 percent from 2021 onwards, while the share of peat area previously burned rises only from 17 to 25 percent."
        %}
    </div>
</div>
<div class="caption">
    Figure 3. Top: fire detections on peat per year, by fire history. Bottom: the share of each year's fire that fell on previously burned peat (red), compared with the share of peat area that had burned before (grey). 2026 runs to early November.
</div>

With this year's El Niño, 2026 was also the biggest fire year on peat since 2015: about 160,000 detections, more than in the El Niño year of 2019 (136,000) but still well below 2015 (274,000).

## Regional Patterns

Repeat burning is concentrated in a few landscapes (Figure 4), mainly the coastal peat of Jambi and South Sumatra, parts of West Kalimantan, and southern Central Kalimantan. In Kalimantan, more than half of all peat that burned did so in two or more different years. Over the whole period, 29% of the peat analysed burned at least once, and 13% burned in two or more years.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_20_burn_frequency.webp" 
            class="img-fluid rounded" 
            alt="Three maps of peat in Sumatra, Kalimantan and Papua, colored by the number of years with fire from 2015 to 2026, from beige for no fire through light orange for one year to dark red for five or more years. The darkest areas are in south-eastern Sumatra, western Kalimantan and along the southern coast of Central Kalimantan. Labels: 36 percent of burned peat burned in two or more years in Sumatra, 53 percent in Kalimantan and 31 percent in Papua."
        %}
    </div>
</div>
<div class="caption">
    Figure 4. Number of years with fire on each peat cell, 2015–2026.
</div>

## Why Fire Returns to the Same Places

Healthy peat swamps are wet and rarely burn. Several things change once they are drained and burned, and most of them do not go away after the fire.

- **Drained peat stays dry.** Canals lower the water table, and dry peat burns easily. [Salmayenti et al. (2025)](https://eprints.whiterose.ac.uk/id/eprint/225066/) found up to 13 times more fire hotspots per km² on drained peat than on peat without canals. The canals are still there after a fire, so the peat stays dry.
- **Fire replaces forest with ferns and shrubs.** In southern Central Kalimantan, [Hoscilo et al. (2011)](https://doi.org/10.1071/WF10029) found that fires became larger and more frequent after drainage, and that most burned peat swamp forest turned into ferns and shrubs rather than growing back into forest. This vegetation dries out quickly and burns easily, so each fire makes the next one more likely.
- **People keep lighting fires there.** Almost all peat fires are started by people, often to clear land. Open, degraded land along canals is easy to reach and cheap to clear with fire.

Together, these make a loop: fire degrades the peat, and degraded peat burns again. This fits the pattern above, where each extra fire raises the risk further and the risk does not fade with time. Breaking the loop takes more than putting out fires. On the Merang peat dome in South Sumatra, [woody vegetation only recovered once the peat was rewetted](https://jukuri.luke.fi/handle/11111/8888), not with fire suppression alone. A modelling study for Central Kalimantan estimated that turning degraded shrubland back into swamp forest could cut fire occurrence by [about 40%](https://doi.org/10.1038/s43247-022-00534-2).

## Sensitivity Checks and Limitations

A fair objection is that burned peat might just sit in fire-prone landscapes, so of course it burns more. To check, I compared previously burned peat only with nearby peat (1–5 km away) that had not burned since 2015. The burned peat was still about eight times more likely to burn. The result also holds when I allow for errors in fire location, and in Sumatra and Kalimantan separately.

A few caveats. Fire detections are not burned area, and smoldering peat fires under thick haze are often missed. Some repeat detections in plantations may be deliberate land-clearing burns. "Not burned since 2015" peat may have burned before 2015, which would make the real difference larger, not smaller. And the peat map stops at about 2.5°N, so Aceh, North Sumatra and North Kalimantan are not included.


## Conclusion

Once peat burns, it stays at risk, and every new fire raises that risk further. In 2026, three quarters of Indonesia's peat fire fell on the quarter of peat that had burned before. This makes the priorities clear. Peat that has burned, especially more than once, is where rewetting and revegetation will prevent the most future fire, and it can be mapped today with free data. And the peat that has never burned must be kept that way, because protecting it before its first fire is the most effective fire prevention there is. It is a simple pattern, but one worth taking seriously in fire and restoration planning.
