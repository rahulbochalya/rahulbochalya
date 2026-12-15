# Rahul Bochalya

**M.Sc. in Artificial Intelligence and Machine Learning** · IIIT Lucknow  
IIT JAM · All India Rank 433

I study how to make useful predictions when only a few outcomes are known and the rest arrive hours later.

## [SignalShift](https://github.com/rahulbochalya/SignalShift) · Ad conversion prediction

**How much can a model learn from the first 20 clicks for a new advertiser?**

I tested this on historical Tencent data from 276 advertisers. Using the outcomes of 20 early clicks per advertiser reduced log loss from **0.11555 to 0.11194** across 576,444 later clicks. The starting estimate used data from other advertisers.

[Read the experiment](https://github.com/rahulbochalya/SignalShift/blob/main/few_shot.py) · [View the results](https://github.com/rahulbochalya/SignalShift/blob/main/few_shot.json)

In the [interactive Criteo demo](https://rahulbochalya.github.io/SignalShift/lab.html), switch between **Observed only** and **Weighted** to see how missing labels change a prediction.

**Tools I use** · Python, pandas, scikit-learn, FastAPI, Docker and GitHub Actions
