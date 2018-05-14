## How to calculate margin?
We can use Contribution Margin III.__
Important to use the same [reference](https://commerce-reporting.com/results/transaction-metrics/). \
So from now on we refer to Contribution Margin III as margin.
## margin = Contribution Margin III

## The reward function
Please join the discussion \
So if we define the _reward = Sales * margin \
will this work or do we have to do something like. \
per listing view, per hour
```python
est = 22 # estimated sales in the actual hour
act = 11 # actual sales we do
marketshare = act/est = 0.5
reward = marketshare * avg(margin)
```
The latter has multiple advantages.
Like sales have a peak during the day.
And you are competing so your potential is better described by market share.