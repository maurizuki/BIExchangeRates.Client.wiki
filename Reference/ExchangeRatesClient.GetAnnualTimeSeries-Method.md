# GetAnnualTimeSeries Method

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Returns the annual average exchange rates of a currency for a specific year range.

```c#
public async Task<AnnualTimeSeriesModel> GetAnnualTimeSeries (int startYear, int endYear, string baseCurrencyIsoCode, string currencyIsoCode, Language language = Language.En);
```

### Parameters

Parameter|Type|Description
---------|----|-----------
startYear|Int32|The start year of the range for the exchange rates.
endYear|Int32|The end year of the range for the exchange rates.
baseCurrencyIsoCode|String|The ISO code of the required currency (case insensitive).
currencyIsoCode|String|The ISO code of the reference currency ("EUR", "USD" or "ITL", case insensitive).
language|[[Language\|Language-Enum]]|The language of the returned data.

### Returns

**Task<[[AnnualTimeSeriesModel|AnnualTimeSeriesModel-Class]]>**  
A task that represents the asynchronous operation. The task result contains the annual average exchange rates of a currency for a specific year range.