Can you judge a supplier's financial health from its accounts alone? I turned that question into a working screening tool.
The business problem: buyers and finance teams need a quick, explainable way to spot risky suppliers before committing stock or credit.
The data: 2,029 credit ratings for 593 listed companies, with 25 financial ratios each. I explored it, cleaned it (handled extreme outliers such as debt/equity values in the thousands) and checked how rating agencies differed (S&P rated 40% of its companies investment grade, Egan-Jones 74%).
What the analysis showed:
• Profitability separated credit quality best: median net margin falls from about 11% at AA to 2% at B
• Leverage matters mainly at the weak end: median debt ratio is about 0.63 up to BB, then 0.74 at B

• Liquidity ratios told me almost nothing, so I dropped them
The deliverable: a 5-ratio scorecard (0 to 10) that places a supplier in High risk, Elevated or Acceptable. On companies held out from testing, about half of those scoring 0 to 3 were rated B or worse, against 8% of those scoring 6 to 10.
Why simple beat complex: a random forest was more accurate (AUC 0.83 vs about 0.76), but I chose the points scorecard because a buyer can understand it, audit it and run it in Excel.
Limits I documented: it's a screening aid rather than a verdict, and the data covers large US-listed companies to 2016.
Tools: Python (pandas, scikit-learn), Excel, CRISP-DM framework. I also wrote a stakeholder map and a full project report.

Dataset link: kaggle.com/code/agewerc/

corporate-credit-rating-forecasting

Feedback welcome!
#DataAnalytics #Python #Excel #DataAnalyst #CreditRisk
