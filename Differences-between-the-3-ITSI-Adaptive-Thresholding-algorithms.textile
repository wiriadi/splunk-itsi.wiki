### "Quantile" algorithm:
* Here, were are actually talking about percentile.
* It uses percentages expressed as decimal values between 0 and 1 (such as .25, .5, etc) to establish thresholds.
* Therefore, -1 is invalid threshold. 1.1 is also invalid threshold.
* Because you must choose percentile threshold values between 0 and 1, this is the only algorithm that will never produce thresholds above or below your historical data minimum and maximum values.
* Let's use cpu% metric for example.
* For a given data collection period, let's say the sample data is as follows:
60, 60, 65, 68, 60, 65, 70, 75, 80, 88

* Let's rearrange it from lowest to highest:
60, 60, 60, 65, 65, 68, 70, 75, 80, 88

* In the above example, sample count is 10

Let's determine the threshold ranges:
* 0.00 = 0 * sample_count = 0 * 10 = 0
* 0.10 = 0.1 * sample_count = 0.1 * 10 = 1 <=== in the above example, KPI value of 60 sits here.
* 0.50 = 0.5 * sample_count = 0.5 * 10 = 5 <=== in the above example, KPI value of 65 sits here.
* 1.00 = 1 * sample_count = 1 * 10 = 10     <=== in the above example, KPI value of 88 sits here.


### "Standard Deviation" algorithm:
* Valid threshold values: can be negative numbers, 0, and positive numbers.
* The mean value is important here.
* The values are the number of thresholds above and below the mean at which to set the thresholds. For example, the default (-2, 2) would set two thresholds: two standard deviations below the mean and two above, respectively.

* Let's use cpu% metric again for example.

* For a given data collection period, let's say the sample data is as follows:
60, 60, 60, 65, 65, 68, 70, 75, 80, 88

* Again, sample count is 10

* Calculation example: https://www.mathsisfun.com/data/standard-deviation.html
* The mean (average) value = (60 + 60 + 60 + 65 + 65 + 68 + 70 + 75 + 80 + 88) / 10 = 69.1
* The variance = ((60-69.1)^2 + (60-69.1)^2 + (60-69.1)^2 + (65-69.1)^2 + (68-69.1)^2 + (70-69.1)^2 + (75-69.1)^2 + (80-69.1)^2 + (88-69.1)^2) / 10 = 79.49
* Standard deviation = square root of 79.49 = 8.91

Let's determine the threshold ranges for the cpu%:
* +3 = mean + 3*std_dev = 69.1 + 3*8.91 = 95.83
* +2 = mean + 2*std_dev = 69.1 + 2*8.91 = 86.92
* +1 = mean + 1*std_dev = 69.1 + 8.91 = 78.01
* 0 = the mean value = 69.1
* -1 = mean - 1*std_dev = 69.1 - 8.91 = 60.19
* -2 = mean - 2*std_dev = 69.1 - 2*8.91 = 51.28


### "Range" algorithm:
* Focuses on the minimum and maximum data points from your historic data and the span between those values (max – min). Your thresholds then become a multiplier of the span added to the minimum. 
* Valid threshold values: can be negative numbers, 0, and positive numbers.
* The span value (the difference between max and min value) is important here.

* Let's use cpu% metric again for example.

For a given data collection period, let's say:
* max cpu usage = 88
* min cpu usage = 60

So the span = max - min = 88 - 60 = 28

Let's determine the threshold ranges for the cpu%:

* +3 = min_value + 3*span = 60 + 3*28 = 144
* +2 = min_value + 2*span = 60 + 2*28 = 116
* +1 = min_value + 1*span = 60 + 28 = 88
* 0 = min_value = 60
* -1 = min_value - 1*span = 60 - 28 = 32
* -2 = min_value - 2*span = 60 - 2*28 = 4