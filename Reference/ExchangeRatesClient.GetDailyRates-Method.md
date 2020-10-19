# GetDailyRates Method

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Returns the daily exchange rates for a specific date for all the available currencies.

```c#
public async Task<DailyRatesModel> GetDailyRates (DateTime referenceDate, string currencyIsoCode, Language language = Language.En);
```

## Parameters

Parameter|Type|Description
---------|----|-----------
referenceDate|DateTime|The reference date for the exchange rates.
currencyIsoCode|String|The ISO code of the reference currency ("EUR", "USD" or "ITL", case insensitive).
language|[[Language\|Language-Enum]]|The language of the returned data.

## Returns

**Task<[[CurrenciesModel|CurrenciesModel-Class]]>**  
A task that represents the asynchronous operation. The task result contains the daily exchange rates for a specific date for all the available currencies.  

Returns the daily exchange rates for a specific date for a list of currencies.

```c#
public async Task<DailyRatesModel> GetDailyRates (DateTime referenceDate, IEnumerable<string> baseCurrencyIsoCodes, string currencyIsoCode, Language language = Language.En);
```

## Parameters

Parameter|Type|Description
---------|----|-----------
referenceDate|DateTime|The reference date for the exchange rates.
baseCurrencyIsoCodes|IEnumerable&lt;String&gt;|The list of ISO codes of the required currencies (case insensitive).
currencyIsoCode|String|The ISO code of the reference currency ("EUR", "USD" or "ITL", case insensitive).
language|[[Language\|Language-Enum]]|The language of the returned data.

## Returns

**Task<[[CurrenciesModel|CurrenciesModel-Class]]>**  
A task that represents the asynchronous operation. The task result contains the daily exchange rates for a specific date for a list of currencies.