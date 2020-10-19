# GetCurrencies Method

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Returns the list of all the available currencies.

```c#
public async Task<CurrenciesModel> GetCurrencies (Language language = Language.En);
```

### Parameters

Parameter|Type|Description
---------|----|-----------
language|[[Language\|Language-Enum]]|The language of the returned data.

### Returns

**Task<[[CurrenciesModel|CurrenciesModel-Class]]>**  
A task that represents the asynchronous operation. The task result contains the list of all the available currencies.