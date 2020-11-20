# ExchangeRatesClient Class

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Provides a wrapper for the REST API of the currency exchange rates.

```c#
public sealed class ExchangeRatesClient : HttpClient, IExchangeRatesClient
```

Inheritance: Object &rarr; HttpMessageInvoker &rarr; [HttpClient](https://docs.microsoft.com/dotnet/api/system.net.http.httpclient) &rarr; ExchangeRatesClient  
Implements: [[IExchangeRatesClient|IExchangeRatesClient-Interface]]

## Constructors

Constructor|Description
-----------|-----------
[[ExchangeRatesClient()\|ExchangeRatesClient-Constructors#exchangeratesclient]]|Initializes a new instance of the ```ExchangeRatesClient``` class using a ```HttpClientHandler``` that is disposed when this instance is disposed.
[[ExchangeRatesClient(HttpMessageHandler)\|ExchangeRatesClient-Constructors#exchangeratesclienthttpmessagehandler]]|Initializes a new instance of the ```ExchangeRatesClient``` class with the specified handler. The handler is disposed when this instance is disposed.
[[ExchangeRatesClient(HttpMessageHandler, Boolean)\|ExchangeRatesClient-Constructors#exchangeratesclienthttpmessagehandler-boolean]]|Initializes a new instance of the ```ExchangeRatesClient``` class with the provided handler, and specifies whether that handler should be disposed when this instance is disposed.

## Methods

Method|Description
------|-----------
[[GetAnnualAverageRates\|ExchangeRatesClient.GetAnnualAverageRates-Method]]|Returns the annual average exchange rates for a specific year.
[[GetAnnualTimeSeries\|ExchangeRatesClient.GetAnnualTimeSeries-Method]]|Returns the annual average exchange rates of a currency for a specific year range.
[[GetCurrencies\|ExchangeRatesClient.GetCurrencies-Method]]|Returns the list of all the available currencies.
[[GetDailyRates\|ExchangeRatesClient.GetDailyRates-Method]]|Returns the daily exchange rates for a specific date.
[[GetDailyTimeSeries\|ExchangeRatesClient.GetDailyTimeSeries-Method]]|Returns the daily exchange rates of a currency for a specific date range.
[[GetLatestRates\|ExchangeRatesClient.GetLatestRates-Method]]|Returns the latest available exchange rates for all the valid currencies.
[[GetMonthlyAverageRates\|ExchangeRatesClient.GetMonthlyAverageRates-Method]]|Returns the monthly average exchange rates for specific month and year.
[[GetMonthlyTimeSeries\|ExchangeRatesClient.GetMonthlyTimeSeries-Method]]|Returns the monthly average exchange rates of a currency for a specific month range.
