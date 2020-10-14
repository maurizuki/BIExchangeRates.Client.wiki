# ExchangeRatesClient Class

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Provides a wrapper for the REST API of the currency exchange rates of Banca d'Italia.

```c#
public sealed class ExchangeRatesClient : IExchangeRatesClient
```

## Constructors

Constructor|Description
-----------|-----------
[[ExchangeRatesClient()\|ExchangeRatesClient-Constructors]]|Initializes a new instance of the ```ExchangeRatesClient``` class.

## Methods

Method|Description
------|-----------
[[GetAnnualAverageRates\|GetAnnualAverageRates-Method]]|Returns the annual average exchange rates for a specific year.
[[GetAnnualTimeSeries\|GetAnnualTimeSeries-Method]]|Returns the annual average exchange rates of a currency for a specific year range.
[[GetCurrencies\|GetCurrencies-Method]]|Returns the list of all the available currencies.
[[GetDailyRates\|GetDailyRates-Method]]|Returns the daily exchange rates for a specific date.
[[GetDailyTimeSeries\|GetDailyTimeSeries-Method]]|Returns the daily exchange rates of a currency for a specific date range.
[[GetLatestRates\|GetLatestRates-Method]]|Returns the latest available exchange rates for all the valid currencies.
[[GetMonthlyAverageRates\|GetMonthlyAverageRates-Method]]|Returns the monthly average exchange rates for specific month and year.
[[GetMonthlyTimeSeries\|GetMonthlyTimeSeries-Method]]|Returns the monthly average exchange rates of a currency for a specific month range.
