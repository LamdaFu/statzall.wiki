Set of data science primitives, with associated properties. Quantiles will have suffixes depending on the precision of the quantile, with min and max precision being the bounds. For example, percentiles will have suffixes q000-q099.

|    NAME_CAPS             |    Name                 |    Cumulative    |    Quantile    | Description                                                                                  |
|--------------------------|-------------------------|------------------|----------------|----------------------------------------------------------------------------------------------|
|    COUNT                 |    count                |    true          |    false       | Count of all instances, null or not                                                          |
|    COUNT_NULL            |    countNull            |    true          |    false       | Count of null instances                                                                      |
|    COUNT_NaN             |    countNaN             |    true          |    false       | Count of instances not a number                                                              |
|    COUNT_USABLE          |    countUsable          |    true          |    false       | Count of instances used for cumulative and quantile metrics                                  |
|    COUNT_DISTINCT        |    countDistinct        |    false         |    false       | Count of distinct usable instances                                                           |
|    MIN                   |    min                  |    true          |    true        | Minimum value.  For unions the character data will come first in order, followed by numerics |
|    MAX                   |    max                  |    true          |    true        | Minimum value.  See min description for note about unions                                    |
|    MEDIAN                |    median               |    false         |    true        | The median value.                                                                            |
|    MEAN                  |    mean                 |    false         |    false       | The sum / countUsable                                                                        |
|    QUADRATIC_MEAN        |    quadraticMean        |    false         |    false       |                                                                                              |
|    SUM                   |    sum                  |    true          |    false       |                                                                                              |
|    SUM_OF_SQUARES        |    sumOfSquares         |    true          |    false       |                                                                                              |
|    VARIANCE              |    variance             |    false         |    false       |                                                                                              |
|    STANDARD_DEVIATION    |    standardDeviation    |    false         |    false       |                                                                                              |
|    MEAN_ABS_DEVIATION    |    meanAbsDeviation     |    false         |    false       |                                                                                              |
|    SKEWNESS              |    skewness             |    false         |    false       |                                                                                              |
|    KURTOSIS              |    kurtosis             |    false         |    false       |                                                                                              |
|    QUANTILE              |    q                    |    false         |    true        |                                                                                              |