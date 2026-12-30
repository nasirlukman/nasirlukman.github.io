---
layout: post
title: "Can Satellites Help Inform Trading Decisions?"
date: 2026-12-01 20:00:00
description: "How satellite imagery can inform trading decisions: Sentinel-1 radar shows which of two Indonesian coal miners was exposed when a river dried in the 2026 El Niño."
tags: [el-nino, coal-mining, sentinel-1, river-monitoring, commodities, indonesia]
categories: ["OSINT"]
og_image: /assets/img/og/post_21_river_map.jpg
---

El Niño is best known in Indonesia for drought and [fires](https://nasirlukman.github.io/blog/2026/peat-repeated-fire/). For open-pit coal mines, though, it is expected to increase production. Rain makes haul roads slippery, fills pits with water, and stops work. Fewer rainy days mean more effective working hours, so more coal can be dug.

But it is not that simple. In Kalimantan, a lot of coal is transported by river, and the same dry season that helps the mine also lowers the water. If the river becomes too shallow for loaded barges, the coal is stuck, no matter how much of it has been dug up.

This is what happened on parts of the Barito River in 2026. Two listed coal companies ship on this river, but they load their barges at very different points along it. For anyone deciding whether to buy, hold, or avoid their shares, it would help to know which of the two is really affected.

In this post, I use Sentinel-1 radar to see where the river shrank, compare that with each company's sales and share price, and look at how far a measurement like this can inform a trading decision.

*This is a simple illustration of how a feature extracted from satellite imagery can relate to the market. It is not investment advice.*

## Same River, Different Place

This is where the two companies load their coal:

* **Alamtri Minerals Indonesia (ADMR)**, formerly Adaro Minerals, loads far upstream at Tuhup Port. Coal from its Lampunut mine goes [76 km by road](https://www.idx.co.id/StaticData/NewsAndAnnouncement/ANNOUNCEMENTSTOCK/From_EREP/202404/8dcb9baea4_33ab03d5aa.pdf) to the port, then down the Barito on small barges. It is [moved to larger barges](https://www.idx.co.id/StaticData/NewsAndAnnouncement/ANNOUNCEMENTSTOCK/From_EREP/202311/f4df5f9529_486d52412a.pdf) much further downstream, at places such as Teluk Timbau and North Kelanis.

* **Adaro Andalan Indonesia (AADI)** loads far downstream, at its own [Kelanis coal terminal](https://adaroindonesia.com/app/webroot/upload/files/Laporan%20Tahunan/AADI%20Annual%20Report%202025.pdf), on the [tidal lower Barito](https://www.rikopedia.com/2026/09/logistik-batubara-macet-sungai-barito.html).

In a spreadsheet, both would say "transport: Barito River". On a map, they are in very different places.

## What the Radar Saw

I used Sentinel-1 radar, which sees through clouds and through the haze of El Niño fires. Calm water looks dark to the radar, while exposed sand and mud look brighter. For every pass since 2017, I measured the water area inside the river corridor and compared it with the same time of year in earlier years.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_river_map.webp" 
            class="img-fluid rounded" 
            alt="Map of south-east Borneo with the Barito and Mahakam rivers. Water area in August to October 2026 against normal: upper Barito near Tuhup minus 21 percent, middle Barito at Buntok minus 14 percent, lower Barito at Kelanis no change, Mahakam at Muara Pahu minus 10 percent."
        %}
    </div>
</div>
<div class="caption">
    Figure 1. Water area in August to October 2026 against the median of the same months in 2017 to 2025.
</div>

From August to October, the Barito had **21%** less water area than usual near Tuhup and **14%** less at Buntok, halfway down. Both were the lowest in the ten years of data. At Kelanis, the water area stayed at its **normal** level. The river shrank most along the route that one company depends on, and not where the other one loads.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_river_animation.webp" 
            class="img-fluid rounded" 
            animated=true
            alt="Animation of monthly Sentinel-1 radar images of the upper, middle, and lower Barito from May to November 2026. From July to October, orange patches of lost water appear along the river at Tuhup and Buntok, while the river at Kelanis stays almost unchanged."
        %}
    </div>
</div>
<div class="caption">
    Figure 2. Monthly radar images of the upper, middle, and lower Barito, May to November 2026. Each image is about 10 km wide. Orange marks the parts of the river that were water in April to June but not in that month.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_buntok_water.webp" 
            class="img-fluid rounded" 
            alt="Line chart of water area at Buntok in 2026 against the usual range from 2017 to 2025. The 2026 line stays near 740 hectares until late June, then falls to about 600 hectares by mid-August and stays there until October. A line marks the third unusually low pass in a row, on 17 August."
        %}
    </div>
</div>
<div class="caption">
    Figure 3. Water area of the Barito around Buntok on each Sentinel-1 pass. Gray: 10th to 90th percentile and median for the same time of year, 2017 to 2025.
</div>

At Buntok, which ADMR's barges have to pass, the water area dropped quickly in July and August. By **17 August**, it had been unusually low (below the 10th percentile for the time of year) on three passes in a row, which I treat as an alarm. It stayed low until October.

Water area is not the same as depth, though, and depth is what a loaded barge needs. A river can become narrower and still keep a deep channel, or keep its width and become too shallow. So 21% less water area does not mean 21% less coal. The radar shows that the river was under stress, and where. Whether barges could still pass has to come from other evidence:

* **Upstream**, the reports agree with the radar. The water level at Tuhup Port was [about 14 m](https://investasi.kontan.co.id/news/sungai-barito-surut-pengiriman-batubara-alamtri-minerals-admr-diproyeksi-turun-40), while 19 to 23 m is ideal. At Muara Teweh, it was [only 0.6 m](https://news.detik.com/berita/d-8629322/sungai-barito-kering-bak-gurun-pasir-transportasi-sungai-hampir-lumpuh), where 5 to 11.5 m is normal. Some producers [declared force majeure](https://www.argusmedia.com/en/news-and-insights/latest-market-news/2869712-barito-river-bottleneck-hits-indonesian-coal-flows).

* **Downstream**, the evidence is mixed. Kelanis was [reported as still navigable](https://www.rikopedia.com/2026/09/logistik-batubara-macet-sungai-barito.html) in September, but [another report](https://www.bigmint.co/insights/detail/indonesia-may-deny-2027-production-quotas-to-coal-miners-missing-domestic-supply-targets-792397) put the depth of the middle and lower Barito at only 3 to 4 m. The water area at Kelanis would not show that.

<details>
  <summary><strong>How I measured the water area</strong></summary>
  <ul>
    <li><strong>Data:</strong> Sentinel-1 GRD images (IW mode, VV polarization) from Google Earth Engine, January 2017 to November 2026. I used one orbit track per site, so the viewing angle is always the same. In 2026, there was one image every 12 days.</li>
    <li><strong>Area:</strong> a box of about 10 by 10 km at each site. Inside it, I only looked at the usual river plus 100 m on each side, where the usual river is water in more than 50% of the observations in the JRC Global Surface Water map. This leaves out most seasonal wetland, but it still includes small tributaries and oxbow lakes inside the box.</li>
    <li><strong>Water:</strong> each image is smoothed with a 30 m median filter, and pixels below &minus;16 dB are counted as water. The threshold is the same for all sites and dates. Wind on the water can make it look brighter, so single images can be wrong.</li>
    <li><strong>Percent change:</strong> the median of all images from August to October 2026 (seven per site), compared with the same median for each year from 2017 to 2025. Normal is the middle value of those nine years. Averaging in other reasonable ways changes the results by about 2 percentage points at most.</li>
    <li><strong>Alarm:</strong> each image is compared with all images from earlier years taken within 30 days of the same date. Three in a row below the 10th percentile is an alarm.</li>
  </ul>
</details>

## What Happened to the Coal

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_q3_volumes.webp" 
            class="img-fluid rounded" 
            alt="Bar chart of coal sales in the third quarter of 2026 against the average quarter of the first half. ADMR on the upper Barito fell 53%. ITMG rose 4%, PTBA 5%, AADI 7% and BUMI 12%."
        %}
    </div>
</div>
<div class="caption">
    Figure 4. Coal sales in Q3 2026 against the average quarter of the first half of 2026, from reported volumes.
</div>

ADMR sold [0.73 million tonnes](https://www.mediakompeten.co.id/admr-laba-bisnis-aluminium) in the third quarter, less than half of its usual amount. AADI, on the same river, sold 7% *more*. As late as 10 September, one broker still [expected](https://investasi.kontan.co.id/news/sungai-barito-surut-pengiriman-batubara-alamtri-minerals-admr-diproyeksi-turun-40) about 1 million tonnes from ADMR.

The other companies in Figure 4 help to put this in context, because each of them moves its coal differently:

* **Indo Tambangraya Megah (ITMG)** was partly exposed. Two of its mines ship on the Mahakam, where it [cut barge loads by about half](https://www.rctiplus.com/news/detail/ekonomi/5469259/indo-tambangraya--itmg--akui-biaya-pengiriman-batu-bara-naik-40-persen-imbas-sungai-mahakam-surut). Its Indominco mine is close to the sea and was not affected, and total sales still rose 4%.

* **Bukit Asam (PTBA)** sends coal [by train](https://ekonomi.bisnis.com/read/20260506/44/1971905/fondasi-tangguh-emas-hitam-menuju-swasembada-energi) from its mines in South Sumatra to the port. Its sales rose 5%.

* **Bumi Resources (BUMI)** has its largest mine near the coast, with a [13 km conveyor](https://www.kpc.co.id/?p=3782) to its own terminal. Its sales rose 12%, the most of the five.

This fits the expectation we started with. In a dry year, the miners that could still get their coal out sold a bit more than before, and the one that depended on the upper river sold much less. Five companies in one quarter cannot prove that the weather was the reason, since sales also depend on orders, quotas, and prices. But ADMR is clearly the exception, and its route is what sets it apart.

## What Happened to the Shares

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_pair.webp" 
            class="img-fluid rounded" 
            alt="Line chart of ADMR and AADI share prices from July to October 2026, set to 100 on 20 August. The two move together until late August. By 30 October, ADMR is down 26 percent and AADI is up 16 percent. A line marks the river alarm at Buntok on 17 August."
        %}
    </div>
</div>
<div class="caption">
    Figure 5. ADMR and AADI share prices around the river alarm at Buntok. Daily closing prices from Yahoo Finance, adjusted for dividends and stock splits.
</div>

The two stocks moved closely together until late August. Counting from 20 August, three days after the river alarm at Buntok, ADMR was **down 26%** by the end of October, and AADI was **up 16%**.

It is tempting to stop here, but the comparison changes when we add the rest of the market:

| | Coal sales, Q3 against H1 average | Share price, 20 August to 30 October |
| --- | --- | --- |
| ADMR | −53% | −26% |
| ITMG | +4% | −2% |
| PTBA | +5% | +35% |
| AADI | +7% | +16% |
| BUMI | +12% | −37% |
| Jakarta index (IHSG) | | −22% |

The Jakarta index fell from [6,502](https://databoks.katadata.co.id/pasar/statistik/6a86cbe3d5cfd/ihsg-menguat-tembus-level-6500-kamis-20-agustus-2026) to [5,057](https://www.fxstreet-id.com/news/ihsg-tutup-oktober-di-5057-anjlok-16-7-dalam-sebulan-di-tengah-tekanan-msci-202610301110) in the same period, so ADMR did only about 4 percentage points worse than the market (the index does not include dividends). BUMI, which increased its sales the most, fell even more than ADMR. The gap between ADMR and AADI is real, but the river explains only part of it at best. The two companies also sell different products: ADMR sells coking coal and now aluminium, while AADI sells thermal coal. And some of ADMR's coal was [delayed rather than lost](https://www.brights.id/en/research-and-news/research-report/alamtri-resources-indonesia-adroij-rp2600-buy-tp-rp3300-coal-laggard-with-intact-price-tailwind).

So there are three separate steps here, and each needs its own evidence. The radar measures the **river**. Port levels and sales figures show the effect on the **company**. The **share price** is one more step away, and that is where the link is weakest.

## From Satellite Image to Trading Decision

A radar image of a river on its own is not very useful to someone deciding on a trade. What makes it useful is the feature extracted from it, and the context we put it in. Here, it is a single number for how much water there is compared with normal, updated on every satellite pass. A number like that can be placed next to sales and share prices, and it can help with a decision in a few ways:

* **It separates companies that look the same on paper.** If you want exposure to coal during El Niño, it matters which part of the river a company loads from.

* **It checks an assumption against what is really happening.** "El Niño means low rivers" sounds reasonable, but in 2023 the Barito barely dropped. I also tested a simple rule on nine coal miners, avoiding the upper-river ones in every El Niño year, and it failed in 2015, 2019 and 2023. The forecast tells you what to watch. The satellite tells you whether it is happening.

* **It lets you update your expectations before the company reports.** A company reports its sales after the quarter ends. The river was already unusually low in the middle of it. That is a reason to lower the sales you expect from the upstream company, to hold a smaller position, or at least to ask how the coal is getting out.

It does not tell you when to buy or sell. In normal quarters, the water level did not help to predict ADMR's sales at all, because once the river is deep enough for a barge, more water does not move more coal. It was not faster than the news here either, so its value was in measuring, place by place, what the news could only describe. It is best read together with coal prices, valuation, and company news. This is also only one drought on one river, with an alarm rule I settled on after seeing the data.

## One Feature Out of Many

River water area is only one feature, from one satellite. The same places are imaged again and again, all year, by several free satellites, and each image holds much more than a river. Few other data sources show so many parts of a business so regularly, without waiting for anyone to report them. For the same coal companies, we could also extract:

| Feature | What it tells you | Possible source |
| --- | --- | --- |
| Rainfall upstream | Is the river likely to drop soon? | Satellite rainfall (CHIRPS) |
| Mining activity | Is the mine still digging? | [Radar coherence](https://nasirlukman.github.io/blog/2026/mine-monitoring/) (Sentinel-1) |
| Stockpile area at the jetty | Is coal piling up instead of leaving? | Sentinel-2, or higher-resolution images |
| Number of barges | Is coal actually moving? | [Vessel detection](https://nasirlukman.github.io/blog/2025/mining-vessel/) (Sentinel-1) |
| **River water area** | **Can loaded barges pass?** | **Sentinel-1 (this post)** |

Each of these is useful alone, but they say much more together. If the river is low while the mine keeps digging and the stockpile grows, the coal is probably *delayed*, and sales may recover later. If the river is low and digging has stopped too, those sales may be *lost*. For the value of a company, that is a big difference, and no single feature can show it.

In practice, each feature becomes one more column in a table, with one row per company and date, next to the data a trading model already uses, such as prices, sales, and weather forecasts. The model can then learn which combinations matter, and use them to adjust the expected sales or the size of a position. Two rules are important here. A feature should only be used from the date it was really available, and it should only stay if it improves the model on data the model has not seen. More features do not automatically make a better model, especially when there are only a few droughts to learn from. And a model that forecasts sales well is still not a trading strategy. For that, the forecast has to be better than what the market already expects, and still pay off after costs and risk.

## So, Can Satellites Help?

For the Barito in 2026, I think they can, mostly in the first part of the decision: understanding the company. We started with a reasonable expectation: a dry year should be good for coal miners. That expectation depends on something easy to overlook, a river that barges can still use. The radar helped to check it, and the answer was different for two companies on the same river. It was useful for asking how much coal each company could sell. It was much less useful for guessing what the shares would do.

This is also what I would take from this post to other companies and other places. Before looking for satellite data, I would ask three questions:

1. **What physical step does this company depend on?** For ADMR, it is the upper Barito. For another company, it could be a port, a reservoir, a road, or a harvest.

2. **Can that step be measured from space, often enough to matter?** A river that changes over weeks suits a satellite that passes every 12 days. A port that closes for two days does not.

3. **Does the measurement add something we did not already know?** This is the hardest one. Here, the river added nothing in normal quarters, and the news was faster in the dry one. What it added was a number for each location, measured the same way since 2017.

A feature that passes all three is worth testing in a model, together with the others in the table above. The next step for this one would be more rivers and more dry seasons, because one drought is enough to show the idea, but not enough to trade on.
---
layout: post
title: "Can Satellites Help Inform Trading Decisions?"
date: 2026-12-01 20:00:00
description: "How satellite imagery can inform trading decisions: Sentinel-1 radar shows which of two Indonesian coal miners was exposed when a river dried in the 2026 El Niño."
tags: [el-nino, coal-mining, sentinel-1, river-monitoring, commodities, indonesia]
categories: ["OSINT"]
og_image: /assets/img/og/post_21_river_map.jpg
---

El Niño is best known in Indonesia for drought and [fires](https://nasirlukman.github.io/blog/2026/peat-repeated-fire/). For open-pit coal mines, though, it is expected to increase production. Rain makes haul roads slippery, fills pits with water, and stops work. Fewer rainy days mean more effective working hours, so more coal can be dug.

But it is not that simple. In Kalimantan, a lot of coal is transported by river, and the same dry season that helps the mine also lowers the water. If the river becomes too shallow for loaded barges, the coal is stuck, no matter how much of it has been dug up.

This is what happened on parts of the Barito River in 2026. Two listed coal companies ship on this river, but they load their barges at very different points along it. For anyone deciding whether to buy, hold, or avoid their shares, it would help to know which of the two is really affected.

In this post, I use Sentinel-1 radar to see where the river shrank, compare that with each company's sales and share price, and look at how far a measurement like this can inform a trading decision.

*This is a simple illustration of how a feature extracted from satellite imagery can relate to the market. It is not investment advice.*

## Same River, Different Place

This is where the two companies load their coal:

* **Alamtri Minerals Indonesia (ADMR)**, formerly Adaro Minerals, loads far upstream at Tuhup Port. Coal from its Lampunut mine goes [76 km by road](https://www.idx.co.id/StaticData/NewsAndAnnouncement/ANNOUNCEMENTSTOCK/From_EREP/202404/8dcb9baea4_33ab03d5aa.pdf) to the port, then down the Barito on small barges. It is [moved to larger barges](https://www.idx.co.id/StaticData/NewsAndAnnouncement/ANNOUNCEMENTSTOCK/From_EREP/202311/f4df5f9529_486d52412a.pdf) much further downstream, at places such as Teluk Timbau and North Kelanis.

* **Adaro Andalan Indonesia (AADI)** loads far downstream, at its own [Kelanis coal terminal](https://adaroindonesia.com/app/webroot/upload/files/Laporan%20Tahunan/AADI%20Annual%20Report%202025.pdf), on the [tidal lower Barito](https://www.rikopedia.com/2026/09/logistik-batubara-macet-sungai-barito.html).

In a spreadsheet, both would say "transport: Barito River". On a map, they are in very different places.

## What the Radar Saw

I used Sentinel-1 radar, which sees through clouds and through the haze of El Niño fires. Calm water looks dark to the radar, while exposed sand and mud look brighter. For every pass since 2017, I measured the water area inside the river corridor and compared it with the same time of year in earlier years.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_river_map.webp" 
            class="img-fluid rounded" 
            alt="Map of south-east Borneo with the Barito and Mahakam rivers. Water area in August to October 2026 against normal: upper Barito near Tuhup minus 21 percent, middle Barito at Buntok minus 14 percent, lower Barito at Kelanis no change, Mahakam at Muara Pahu minus 10 percent."
        %}
    </div>
</div>
<div class="caption">
    Figure 1. Water area in August to October 2026 against the median of the same months in 2017 to 2025.
</div>

From August to October, the Barito had **21%** less water area than usual near Tuhup and **14%** less at Buntok, halfway down. Both were the lowest in the ten years of data. At Kelanis, the water area stayed at its **normal** level. The river shrank most along the route that one company depends on, and not where the other one loads.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_river_animation.webp" 
            class="img-fluid rounded" 
            animated=true
            alt="Animation of monthly Sentinel-1 radar images of the upper, middle, and lower Barito from May to November 2026. From July to October, orange patches of lost water appear along the river at Tuhup and Buntok, while the river at Kelanis stays almost unchanged."
        %}
    </div>
</div>
<div class="caption">
    Figure 2. Monthly radar images of the upper, middle, and lower Barito, May to November 2026. Each image is about 10 km wide. Orange marks the parts of the river that were water in April to June but not in that month.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_buntok_water.webp" 
            class="img-fluid rounded" 
            alt="Line chart of water area at Buntok in 2026 against the usual range from 2017 to 2025. The 2026 line stays near 740 hectares until late June, then falls to about 600 hectares by mid-August and stays there until October. A line marks the third unusually low pass in a row, on 17 August."
        %}
    </div>
</div>
<div class="caption">
    Figure 3. Water area of the Barito around Buntok on each Sentinel-1 pass. Gray: 10th to 90th percentile and median for the same time of year, 2017 to 2025.
</div>

At Buntok, which ADMR's barges have to pass, the water area dropped quickly in July and August. By **17 August**, it had been unusually low (below the 10th percentile for the time of year) on three passes in a row, which I treat as an alarm. It stayed low until October.

Water area is not the same as depth, though, and depth is what a loaded barge needs. A river can become narrower and still keep a deep channel, or keep its width and become too shallow. So 21% less water area does not mean 21% less coal. The radar shows that the river was under stress, and where. Whether barges could still pass has to come from other evidence:

* **Upstream**, the reports agree with the radar. The water level at Tuhup Port was [about 14 m](https://investasi.kontan.co.id/news/sungai-barito-surut-pengiriman-batubara-alamtri-minerals-admr-diproyeksi-turun-40), while 19 to 23 m is ideal. At Muara Teweh, it was [only 0.6 m](https://news.detik.com/berita/d-8629322/sungai-barito-kering-bak-gurun-pasir-transportasi-sungai-hampir-lumpuh), where 5 to 11.5 m is normal. Some producers [declared force majeure](https://www.argusmedia.com/en/news-and-insights/latest-market-news/2869712-barito-river-bottleneck-hits-indonesian-coal-flows).

* **Downstream**, the evidence is mixed. Kelanis was [reported as still navigable](https://www.rikopedia.com/2026/09/logistik-batubara-macet-sungai-barito.html) in September, but [another report](https://www.bigmint.co/insights/detail/indonesia-may-deny-2027-production-quotas-to-coal-miners-missing-domestic-supply-targets-792397) put the depth of the middle and lower Barito at only 3 to 4 m. The water area at Kelanis would not show that.

<details>
  <summary><strong>How I measured the water area</strong></summary>
  <ul>
    <li><strong>Data:</strong> Sentinel-1 GRD images (IW mode, VV polarization) from Google Earth Engine, January 2017 to November 2026. I used one orbit track per site, so the viewing angle is always the same. In 2026, there was one image every 12 days.</li>
    <li><strong>Area:</strong> a box of about 10 by 10 km at each site. Inside it, I only looked at the usual river plus 100 m on each side, where the usual river is water in more than 50% of the observations in the JRC Global Surface Water map. This leaves out most seasonal wetland, but it still includes small tributaries and oxbow lakes inside the box.</li>
    <li><strong>Water:</strong> each image is smoothed with a 30 m median filter, and pixels below &minus;16 dB are counted as water. The threshold is the same for all sites and dates. Wind on the water can make it look brighter, so single images can be wrong.</li>
    <li><strong>Percent change:</strong> the median of all images from August to October 2026 (seven per site), compared with the same median for each year from 2017 to 2025. Normal is the middle value of those nine years. Averaging in other reasonable ways changes the results by about 2 percentage points at most.</li>
    <li><strong>Alarm:</strong> each image is compared with all images from earlier years taken within 30 days of the same date. Three in a row below the 10th percentile is an alarm.</li>
  </ul>
</details>

## What Happened to the Coal

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_q3_volumes.webp" 
            class="img-fluid rounded" 
            alt="Bar chart of coal sales in the third quarter of 2026 against the average quarter of the first half. ADMR on the upper Barito fell 53%. ITMG rose 4%, PTBA 5%, AADI 7% and BUMI 12%."
        %}
    </div>
</div>
<div class="caption">
    Figure 4. Coal sales in Q3 2026 against the average quarter of the first half of 2026, from reported volumes.
</div>

ADMR sold [0.73 million tonnes](https://www.mediakompeten.co.id/admr-laba-bisnis-aluminium) in the third quarter, less than half of its usual amount. AADI, on the same river, sold 7% *more*. As late as 10 September, one broker still [expected](https://investasi.kontan.co.id/news/sungai-barito-surut-pengiriman-batubara-alamtri-minerals-admr-diproyeksi-turun-40) about 1 million tonnes from ADMR.

The other companies in Figure 4 help to put this in context, because each of them moves its coal differently:

* **Indo Tambangraya Megah (ITMG)** was partly exposed. Two of its mines ship on the Mahakam, where it [cut barge loads by about half](https://www.rctiplus.com/news/detail/ekonomi/5469259/indo-tambangraya--itmg--akui-biaya-pengiriman-batu-bara-naik-40-persen-imbas-sungai-mahakam-surut). Its Indominco mine is close to the sea and was not affected, and total sales still rose 4%.

* **Bukit Asam (PTBA)** sends coal [by train](https://ekonomi.bisnis.com/read/20260506/44/1971905/fondasi-tangguh-emas-hitam-menuju-swasembada-energi) from its mines in South Sumatra to the port. Its sales rose 5%.

* **Bumi Resources (BUMI)** has its largest mine near the coast, with a [13 km conveyor](https://www.kpc.co.id/?p=3782) to its own terminal. Its sales rose 12%, the most of the five.

This fits the expectation we started with. In a dry year, the miners that could still get their coal out sold a bit more than before, and the one that depended on the upper river sold much less. Five companies in one quarter cannot prove that the weather was the reason, since sales also depend on orders, quotas, and prices. But ADMR is clearly the exception, and its route is what sets it apart.

## What Happened to the Shares

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid 
            path="assets/img/post_21_pair.webp" 
            class="img-fluid rounded" 
            alt="Line chart of ADMR and AADI share prices from July to October 2026, set to 100 on 20 August. The two move together until late August. By 30 October, ADMR is down 26 percent and AADI is up 16 percent. A line marks the river alarm at Buntok on 17 August."
        %}
    </div>
</div>
<div class="caption">
    Figure 5. ADMR and AADI share prices around the river alarm at Buntok. Daily closing prices from Yahoo Finance, adjusted for dividends and stock splits.
</div>

The two stocks moved closely together until late August. Counting from 20 August, three days after the river alarm at Buntok, ADMR was **down 26%** by the end of October, and AADI was **up 16%**.

It is tempting to stop here, but the comparison changes when we add the rest of the market:

| | Coal sales, Q3 against H1 average | Share price, 20 August to 30 October |
| --- | --- | --- |
| ADMR | −53% | −26% |
| ITMG | +4% | −2% |
| PTBA | +5% | +35% |
| AADI | +7% | +16% |
| BUMI | +12% | −37% |
| Jakarta index (IHSG) | | −22% |

The Jakarta index fell from [6,502](https://databoks.katadata.co.id/pasar/statistik/6a86cbe3d5cfd/ihsg-menguat-tembus-level-6500-kamis-20-agustus-2026) to [5,057](https://www.fxstreet-id.com/news/ihsg-tutup-oktober-di-5057-anjlok-16-7-dalam-sebulan-di-tengah-tekanan-msci-202610301110) in the same period, so ADMR did only about 4 percentage points worse than the market (the index does not include dividends). BUMI, which increased its sales the most, fell even more than ADMR. The gap between ADMR and AADI is real, but the river explains only part of it at best. The two companies also sell different products: ADMR sells coking coal and now aluminium, while AADI sells thermal coal. And some of ADMR's coal was [delayed rather than lost](https://www.brights.id/en/research-and-news/research-report/alamtri-resources-indonesia-adroij-rp2600-buy-tp-rp3300-coal-laggard-with-intact-price-tailwind).

So there are three separate steps here, and each needs its own evidence. The radar measures the **river**. Port levels and sales figures show the effect on the **company**. The **share price** is one more step away, and that is where the link is weakest.

## From Satellite Image to Trading Decision

A radar image of a river on its own is not very useful to someone deciding on a trade. What makes it useful is the feature extracted from it, and the context we put it in. Here, it is a single number for how much water there is compared with normal, updated on every satellite pass. A number like that can be placed next to sales and share prices, and it can help with a decision in a few ways:

* **It separates companies that look the same on paper.** If you want exposure to coal during El Niño, it matters which part of the river a company loads from.

* **It checks an assumption against what is really happening.** "El Niño means low rivers" sounds reasonable, but in 2023 the Barito barely dropped. I also tested a simple rule on nine coal miners, avoiding the upper-river ones in every El Niño year, and it failed in 2015, 2019 and 2023. The forecast tells you what to watch. The satellite tells you whether it is happening.

* **It lets you update your expectations before the company reports.** A company reports its sales after the quarter ends. The river was already unusually low in the middle of it. That is a reason to lower the sales you expect from the upstream company, to hold a smaller position, or at least to ask how the coal is getting out.

It does not tell you when to buy or sell. In normal quarters, the water level did not help to predict ADMR's sales at all, because once the river is deep enough for a barge, more water does not move more coal. It was not faster than the news here either, so its value was in measuring, place by place, what the news could only describe. It is best read together with coal prices, valuation, and company news. This is also only one drought on one river, with an alarm rule I settled on after seeing the data.

## One Feature Out of Many

River water area is only one feature, from one satellite. The same places are imaged again and again, all year, by several free satellites, and each image holds much more than a river. Few other data sources show so many parts of a business so regularly, without waiting for anyone to report them. For the same coal companies, we could also extract:

| Feature | What it tells you | Possible source |
| --- | --- | --- |
| Rainfall upstream | Is the river likely to drop soon? | Satellite rainfall (CHIRPS) |
| Mining activity | Is the mine still digging? | [Radar coherence](https://nasirlukman.github.io/blog/2026/mine-monitoring/) (Sentinel-1) |
| Stockpile area at the jetty | Is coal piling up instead of leaving? | Sentinel-2, or higher-resolution images |
| Number of barges | Is coal actually moving? | [Vessel detection](https://nasirlukman.github.io/blog/2025/mining-vessel/) (Sentinel-1) |
| **River water area** | **Can loaded barges pass?** | **Sentinel-1 (this post)** |

Each of these is useful alone, but they say much more together. If the river is low while the mine keeps digging and the stockpile grows, the coal is probably *delayed*, and sales may recover later. If the river is low and digging has stopped too, those sales may be *lost*. For the value of a company, that is a big difference, and no single feature can show it.

In practice, each feature becomes one more column in a table, with one row per company and date, next to the data a trading model already uses, such as prices, sales, and weather forecasts. The model can then learn which combinations matter, and use them to adjust the expected sales or the size of a position. Two rules are important here. A feature should only be used from the date it was really available, and it should only stay if it improves the model on data the model has not seen. More features do not automatically make a better model, especially when there are only a few droughts to learn from. And a model that forecasts sales well is still not a trading strategy. For that, the forecast has to be better than what the market already expects, and still pay off after costs and risk.

## Closing Remarks?

We started with a reasonable expectation: a dry year should be good for coal miners. That expectation depends on something easy to overlook, a river that barges can still use. The radar helped to check it, and the answer was different for two companies on the same river. It was useful for asking how much coal each company could sell. It was much less useful for guessing what the shares would do.

This is also what I would take from this post to other companies and other places. Before looking for satellite data, I would ask three questions:

1. **What physical step does this company depend on?** For ADMR, it is the upper Barito. For another company, it could be a port, a reservoir, a road, or a harvest.

2. **Can that step be measured from space, often enough to matter?** A river that changes over weeks suits a satellite that passes every 12 days. A port that closes for two days does not.

3. **Does the measurement add something we did not already know?** This is the hardest one. Here, the river added nothing in normal quarters, and the news was faster in the dry one. What it added was a number for each location, measured the same way since 2017.

A feature that passes all three is worth testing in a model, together with the others in the table above. The next step for this one would be more rivers and more dry seasons, because one drought is enough to show the idea, but not enough to trade on.

