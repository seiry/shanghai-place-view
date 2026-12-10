# Shanghai Place View

> [!IMPORTANT]
> **This project is archived.** The Shanghai government closed the open data API this site
> collected from (the scenic-area visitor feed behind https://travel.whlyj.sh.gov.cn/scenicArea.html),
> so the data can no longer be updated. Collection stopped on 2025-03-06.
>
> **本项目已归档。** 上海市文旅局关闭了本站采集数据所用的景区客流接口，数据已无法继续更新，
> 最后一次采集是 2025-03-06。

## Why

I started this in June 2022, right after the Shanghai lockdown, to watch how the crowds at
Shanghai Disneyland came back through the pandemic. Looking at the numbers now, it is hard
not to feel how much the world has moved on since then.

2022 年 6 月上海解封后不久做了这个项目，本意是看疫情期间上海迪士尼的客流怎么变化。
如今回头看这些数字，只觉时过境迁。

## Data

The full database is published as a SQLite file in the
[`data-final` release](https://github.com/seiry/shanghai-place-view/releases/tag/data-final).
It holds what was collected from 2023-08-10 to 2025-03-06; the data from 2022 to mid 2023
lived in an earlier database and is not included.

- `spot`: 166 scenic areas (`spotId`, `name`)
- `log`: 2,552,947 rows, one per scenic area per snapshot, 17,121 snapshots taken about
  every 20 minutes (`num` visitors in the area at that moment, `dayNum` visitors so far that
  day, only reported by 93 areas, `time` Unix seconds)
- Gaps: 2023-12-12 to 2024-01-09 and 2024-05-25 to 2024-12-10 have no data.
- The Shanghai International Resort areas (spot 102, 103 Disneyland, 104, 106, 107) all
  report the same resort-wide count.

```sh
gunzip shanghai-place-view.db.gz
sqlite3 shanghai-place-view.db "select date(time, 'unixepoch', '+8 hours') day, max(num) peak from log where spotId = 103 group by day order by peak desc limit 5"
```

## screen shot

![screen shot](./img/screenshot.png)

## cron job

https://github.com/seiry/cron-jobs

[![shanghai scheduled Curl](https://github.com/seiry/cron-jobs/actions/workflows/shanghai-curl.yml/badge.svg)](https://github.com/seiry/cron-jobs/actions/workflows/shanghai-curl.yml)

## interesting links

- https://publications.scss.tcd.ie/theses/diss/2022/TCD-SCSS-DISSERTATION-2022-120.pdf
- https://travel.whlyj.sh.gov.cn/scenicArea.html
