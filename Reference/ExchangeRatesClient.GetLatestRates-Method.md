# GetLatestRates Method

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Returns the latest available exchange rates for all the valid currencies.

```c#
public async Task<LatestRatesModel> GetLatestRates (Language language = Language.En);
```

### Parameters

Parameter|Type|Description
---------|----|-----------
language|[[Language\|Language-Enum]]|The language of the returned data.

### Returns

**Task<[[LatestRatesModel|LatestRatesModel-Class]]>**  
A task that represents the asynchronous operation. The task result contains the latest available exchange rates for all the valid currencies.