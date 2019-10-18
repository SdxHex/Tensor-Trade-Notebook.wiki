# Tensor Trade with LSTM series prediction
### Collection of thoughts and notes about my experience trying to beat the market. 
> Resources:
GITHUB Author @NotAdamKing
https://github.com/cauchyturing/UCR_Time_Series_Classification_Deep_Learning_Baseline 
https://discordapp.com/channels/592446624882491402/593538654857723909
https://towardsdatascience.com/trade-smarter-w-reinforcement-learning-a5e91163f315 

GITHUB Author @hootnuot
https://github.com/hootnot/oandapyV20-examples 
http://developer.oanda.com/rest-live-v20/instrument-ep/

GITHUB Author @philipperemy
https://github.com/philipperemy/FX-1-Minute-Data/blob/master/download_all_fx_data.py 

https://en.wikipedia.org/wiki/Sortino_ratio
> 

Get sources for Forex: 
We can add more exchanges to the tickers list which is used throughout the modules.
Note: Most of the tickers are in the {CUR_CUR} format. This snippet needs the "EURUSD" so we need to replace it. Data is stored in a local SQL DB with the bid and ask price. Currently, we use the ask and resample this in the OHLC format. 
***

