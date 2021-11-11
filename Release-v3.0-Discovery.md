## Summary

| Feature                                                                         | Priority | Effort | Include in 3.0 |
| ------------------------------------------------------------------------------- | -------- | ------ | -------------- |
| [Time Series Improvements](#time-series-improvements)                           |          |        |                |
| [Location Comparison](#location-comparison)                                     |          |        |                |
| [Table + Data Download](#table--data-download)*                                 |          |        |                |
| [Report Export](#report-export)*                                                |          |        |                |
| [Update Summary for Selected Locations](#update-summary-for-selected-locations) |          |        |                |
| [Sub-precinct Geography](#sub-precinct-geography)                               |          |        |                |

\*action items for CPAL team

**Target Release Date:** TBD

## Time Series Improvements

### Goals

Notes from last release discovery:

- tell story between important events and the impact they have had on evictions (eg. moratoriums, rent assistance, etc.)

### Discussion

- which events would we want to show on the time series?
  - will the CPAL team want access via CMS to add new events?

### Notes

- include federal moratorium, texas supreme court emergency order, potential state-level events.
  - potential for both date ranges and individual date
  - CPAL team to provide events
- add preset views of common location comparisons (**feature**)
  - based on region, or common properties (population, # renter households)
  - ~5 presets, provided by CPAL team
- provide events via github data file


## Time Range Comparison 

- allow for multiple time range comparisons (compare to pre-covid, seasonal trends)

### Discussion

- what should multiple time range comparisons look like?

### Notes

- pre-covid comparison is most common
- comparison to historical average
- Lane follow up with potential solution

## Location Comparison

### Goals

_Request from initial scope document:_

> The website should allow the user to compare two or more geographies side-by-side.

From previous discovery iteration:

- should allow filing rate comparison (allowing smaller regions vs larger region comparisons)
- help user's understand stories between high eviction vs low eviction areas

### Discussion

- prototype solution: https://deploy-preview-120--north-texas-evictions.netlify.app/

### Notes

- proposed solution acceptable for side-by-side
- for different year comparison, integrate into location panel (see Time Range Comparison feature)

## Table + Data Download

### Goals

_From Michael via email:_

> One of my main thoughts has to do with maybe a longer-term addition to the site, but I would love the ability to allow users to select multiple geographies and have it present a table that can be exported summarizing evictions across specific date ranges (by month, week etc.) for their personal use.

- allow user's to see summary of data for regions they are interested in
- allow user's to aggregate data for given time ranges (weekly, monthly, etc.)
- allow user's to export data files for personal use
- for data journalists and experts (advanced usage)

### Discussion

- would adding a "download data" button in the location comparison meet the goals for this feature
  - if not, what additional features are needed?

### Notes

- **FOLLOW UP**: CPAL team to provide a sample of what this export should look like? (e.g sample csv file)
- use totals for data (w/o case number)

## Report Export

### Goals

- allow users to generate a report for offline use
- hand out at meetings / advocate groups
- for elected staff, students (etc.)

### Discussion

- what will they use this report for?
- what data should be prioritized? (map, time series, table, etc.)
- for users less comfortable navigating the digital tool
  - identify trend + where they're happening

### Notes

- **ACTION ITEM: CPAL team to provide sample of what export should contain**
- top: map of geometry, bottom: columns for data points, include time series (multiple, for different metrics and ranges)
- potential for comparison

## Update Summary for Selected Locations

### Goals

- allow users to get a summary of data for locations they are interested in

### Discussion

- **proposed solution**: add a selection control to the summary card where user's can toggle between a summary for "All data" and "selected locations"

![summary preview](https://github.com/Hyperobjekt/north-texas-evictions/raw/development/public/assets/summary-preview.png)

### Notes

- accepted

## Sub-precinct Geography

### Goals

From Michael via email:

> In Dallas County there are only boundaries for the JP courts overall but none for the sub-precincts (JP Court 1-1, and 1-2 are both in JP 1). ... would we be able to implement a summary of the sub-precincts within the time series page? So that we still keep that information despite not being able to map it exactly.

- allow comparison of sub-precincts within Dallas County

### Discussion

- where should we prompt the sub-precinct selection? (search?)

### Notes

- view via preset or search
OR
- split time series into sub-precincts when viewing time series
  - show sub-precincts nested under the precinct

## Additions

- add years to chart axis
- bug: when switching to monthly aggregate view for all time, the span across years is not correct
