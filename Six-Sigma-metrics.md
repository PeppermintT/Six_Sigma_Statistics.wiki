## This Wiki summarises key six sigma metrics

* Defects per million opportunities
* Defects per unit
* First time yields
* Rolled throughput yield

## Defects per million opportunities

Formula:
(Number of defects in a sample/opportunities for defects in the sample) *1,000,000

Example:
A garden supplier examines the quality of their order process, it might sample order forms. If each form has 10 fields, there are 10 opportunities for error on each form. If the suppliers reviews 100 forms, there are 10*100 = 1000 total opportunties for errors.

Say during the review the supplier finds 5 errors (aka defects) the calculation is (5/1000) * 1,000,000 = 5000 defects per million opportunities.

## Defects per Unit
This metrics provides an indication of the average level of quality

Formula:
Number of defects found/ number of units in sample

Example:
A book publisher prints 10,000 books and pulls 100 books for quality checks.

It is discovered that:
 - 6 books are missing pages;
 - 2 books have a torn cover and missing pages; (4 defects)
 - 4 books have lose spines;
 - 2 books have incorrect printing and incorrect text alignment (4 defects)

There are 18 defects in total - we are counting defects not books.

The DPU is 18/100 = 0.18. Here we have 0.18 defects on average.

## First Time Yield(FTY)

This metric captures the ratio of units produced to units attempted to produce. If you put 20 loaves of bread in the oven and 18 come out edible, you have not produced 20 loaves of bread.

Formula:
number of good units produced/number of units entering the process

Often there are multiple processes:
* Process A - 100 units enter, 95 exist
* Process B - 95 units enter and 85 good units exits
* Process C - 85 units enter and 80 good exit.

FTY
* 95/100 = 0.95 =  FTY for process A
* 85/95 =0.89 = FTY for process B
* 80/85 = 0.94 = FTY for process C

The overall FTY is 0.95 * 0.89 * 0.94 = 0.79

## Rolled Throughput Yield (RTY)

The RTY is similar to the First Time Yield (FTY), however it takes account of rework needed.

Formula:
(number of units entering process - (scrap + rework))/number of units entering process

Example:
*  100 units enter process A, 5 scrapped, 5 reworked. 95 produced
*  95 units enter process B, 10 scrapped, 5 reworked. 85 produced
*  85 units enter process C, 5 scrapped, 15 reworked. 80 produced

RTY calc:

* 100 -(5+5) = 90, 90/100 is 0.9 RTY for A
* 95 - (10+5) = 80, 80/95 = 0.84 RYT for B
* 85 - (5+15) = 65, 65/85 = 0.76 for RTY for C


0.9 * 0.84 * 0.76 = 0.574

Total process RTY is 0.574. A low RTY indicates waste in process in the form of rework.