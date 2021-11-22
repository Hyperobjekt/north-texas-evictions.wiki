### Summary

- Priority estimates: 1-5, where 1 is highest priority and 5 is lowest priority
- Effort estimates: 1-5, where 1 is least effort to implement, and 5 is most effort to implement

| Feature                                                                         | Priority | Effort | Tentative Release |
| ------------------------------------------------------------------------------- | -------- | ------ | ----------------- |
| [Time Series Events](#time-series-events)                                       | 4        | 2      | 2.4               |
| [Time Range Comparison](#time-range-comparison)                                 | 2        | 3      | 2.2               |
| [Preset Views](#preset-views)*                                                  | 2        | 2      | 2.2               |
| [Location Comparison](#location-comparison)                                     | 3        | 1      | 2.1               |
| [Table + Data Download](#table--data-download)\*                                | 4        | 2      | 2.4               |
| [Report Export](#report-export)\*                                               | 3        | 5      | 2.3               |
| [Update Summary for Selected Locations](#update-summary-for-selected-locations) | 1        | 1      | 2.1               |
| [Sub-precincts in Time Series](#sub-precincts-in-time-series)                   | 1        | 3      | 2.1               |

\*action items for CPAL team

**Target Release Date:** TBD

## Time Series Events

### Goals

Notes from last release discovery:

- tell story between important events and the impact they have had on evictions (eg. moratoriums, rent assistance, etc.)

### Discussion

- which events would we want to show on the time series?
  - will the CPAL team want access via CMS to add new events?

### Notes

- include federal moratorium, texas supreme court emergency order, potential state-level events.
  - potential for both date ranges and individual date
- CPAL team to provide events via github data file
- Dates provided so far by the CPAL team (via email) 
     - Federal Moratorium
          - September 4, 2020: CDC Eviction Moratorium Order begins.
          - August 26, 2021: CDC Eviction Moratorium Order ends when the United States Supreme Court blocks the Order.
     - State of Texas
          - March 31, 2021: Texas Supreme Court's 34th Emergency Order expires, effectively ending enforcement of CDC Eviction Moratorium statewide.
     - Other: There have been 44 emergency orders from the Texas Supreme Court since the start of COVID, so, in theory, there are many more milestones we could add to the time series, but the March 31st date is the most significant because Justices of the Peace were effectively told they no longer needed to enforce the CDC Moratorium.


## Time Range Comparison

- allow for multiple time range comparisons (compare to pre-covid, seasonal trends)

### Discussion

- what should time range comparisons look like?

### Notes

- comparison to pre-covid
- could look something like [the ETS comparison to average in the "changes in eviction filings" section](https://evictionlab.org/eviction-tracking/houston-tx/#changes-in-eviction-filings)
- integrate into location panel

## Preset Views

### Goals

discussed in release v3.0 discovery meeting:

- provide user's with preset views for common comparisons

### Notes

- add preset selection for views of common location comparisons
  - based on region, or common properties (population, # renter households)
  - ~5 presets
- could serve as an entry point to the tool
- **FOLLOW UP**: CPAL team to provide preset views

**Follow up from Nov. 19 email:**

We've evolved our thinking on this a bit. After discussing, it seems like the most important preset features are:
- Ability for the user to compare present-day data to pre-COVID. Since we have limited data, let's say pre-COVID = 2019 data.
- Some call-out for top 5 eviction filing locations and eviction filing rate locations, based on whatever geography and time is selected by the user (e.g., if I had census tracts selected for Dallas County for 2021, this call-out would feature the top 5 tracts in eviction filings and the top 5 tracts in eviction filing rates).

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

- allow user's to access more detailed data for regions they are interested in
- ~~allow user's to aggregate data for given time ranges (weekly, monthly, etc.)~~
- allow user's to export data files for personal use
- for data journalists and experts (advanced usage, more technical users)

### Discussion

- would adding a "download data" button in the location comparison meet the goals for this feature
  - if not, what additional features are needed?

### Notes

- a "download data" option on the location card should meet the goals for this feature
- **FOLLOW UP**: CPAL team to provide a sample of what this export should look like? (e.g sample csv file)

**Follow up from Nov. 19 email:**

- Owen and Michael will follow with more thoughts on this, but would it be possible to offer both a wide and tall download option for users? If not feasible, then we would prioritize the wide option over the tall.

## Report Export

### Goals

- allow users to generate a report for offline use
- hand out at meetings / advocate groups
- for elected staff, students (less technical users)

### Discussion

- what will they use this report for?
- what data should be prioritized? (map, time series, table, etc.)
- for users less comfortable navigating the digital tool
  - identify trend + where they're happening

### Notes

- **ACTION ITEM: CPAL team to provide sample of what export should contain**
- top: map of geometry, bottom: columns for data points, include time series (multiple, for different metrics and ranges)
- potential need for comparison

**Follow up from Nov. 19 email:**

- What if, instead of a report (like the school-level reports in the CRE), we had a screenshot and/or 'download chart' function instead? As we were discussing internally, we're not sure we need reports in the same way that we did with the CRE. Rather, users need to be able to grab snippets of info for various purposes -- e.g., to add to a slide in a presentation -- that could probably be accomplished with a screenshot feature (like the little camera in the CRE) or a download chart feature (like a button on the map, time series, and place summary cards that would download the image as a png). If this is feasible, then we don't actually need a formal report export option. If this is not feasible, then the report export would become very low priority (5) because of the complexity of solving for a number of possible use cases.

## Update Summary for Selected Locations

### Goals

- allow users to get a summary of data for locations they are interested in

### Discussion

- **proposed solution**: add a selection control to the summary card where user's can toggle between a summary for "All data" and "selected locations"

![summary preview](https://github.com/Hyperobjekt/north-texas-evictions/raw/development/public/assets/summary-preview.png)

### Notes

- proposed solution satisfies the goals for this feature

## Sub-precincts In Time Series

### Goals

From Michael via email:

> In Dallas County there are only boundaries for the JP courts overall but none for the sub-precincts (JP Court 1-1, and 1-2 are both in JP 1). ... would we be able to implement a summary of the sub-precincts within the time series page? So that we still keep that information despite not being able to map it exactly.

- allow comparison of sub-precincts within Dallas County

### Discussion

- where should we prompt the sub-precinct selection? (search?)

### Notes

- Desired approach: allow user to split time series into sub-precincts when viewing Dallas precincts on time series
  - show sub-precincts nested under the precinct

## Additional Discussion

- bug: add years to chart axis labels when spanning multiple years (e.g. Jan '19, Jan '20, etc.)
- bug: when switching to monthly aggregate view for all time, the span across years is not correct
