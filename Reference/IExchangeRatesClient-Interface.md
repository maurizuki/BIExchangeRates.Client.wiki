# IExchangeRatesClient Interface

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Defines a wrapper for the REST API of the currency exchange rates.

```c#
public interface IExchangeRatesClient
```

Derived
* [[BIExchangeRates.Client.ExchangeRatesClient|ExchangeRatesClient-Class]]

## Methods

Method|Description
------|-----------
[[GetAnnualAverageRates\|IExchangeRatesClient.GetAnnualAverageRates-Method]]|Returns the annual average exchange rates for a specific year.
[[GetAnnualTimeSeries\|IExchangeRatesClient.GetAnnualTimeSeries-Method]]|Returns the annual average exchange rates of a currency for a specific year range.
[[GetCurrencies\|IExchangeRatesClient.GetCurrencies-Method]]|Returns the list of all the available currencies.
[[GetDailyRates\|IExchangeRatesClient.GetDailyRates-Method]]|Returns the daily exchange rates for a specific date.
[[GetDailyTimeSeries\|IExchangeRatesClient.GetDailyTimeSeries-Method]]|Returns the daily exchange rates of a currency for a specific date range.
[[GetLatestRates\|IExchangeRatesClient.GetLatestRates-Method]]|Returns the latest available exchange rates for all the valid currencies.
[[GetMonthlyAverageRates\|IExchangeRatesClient.GetMonthlyAverageRates-Method]]|Returns the monthly average exchange rates for specific month and year.
[[GetMonthlyTimeSeries\|IExchangeRatesClient.GetMonthlyTimeSeries-Method]]|Returns the monthly average exchange rates of a currency for a specific month range.
