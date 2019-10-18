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

`#https://github.com/philipperemy/FX-1-Minute-Data/blob/master/download_all_fx_data.py GITHUB Author @philipperemy
from api import download_fx_m1_data, download_fx_m1_data_year
 tickers = ["EUR_USD"]
    for ticker in tickers:
        exchange = ticker
        ticker = ticker.replace("_", "")
        year = int(2018)
        print(ticker)
        output_folder = os.path.join('output', ticker)
        mkdir_p(output_folder)
        try:
            while True:
                could_download_full_year = False
                try:
                    output_filename = download_fx_m1_data_year(year, ticker)
                    shutil.move(output_filename, os.path.join(output_folder, output_filename))
                    could_download_full_year = True
                except:
                    pass  # lets download it month by month.
                month = 1
                while not could_download_full_year and month <= 12:
                    output_filename = download_fx_m1_data(str(year), str(month), ticker)
                    shutil.move(output_filename, os.path.join(output_folder, output_filename))
                    month += 1
                year += 1`
`