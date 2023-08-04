# BIExchangeRates.Client wiki

[![language](https://img.shields.io/github/languages/top/maurizuki/BIExchangeRates.Client)](https://github.com/maurizuki/BIExchangeRates.Client)
[![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/maurizuki/BIExchangeRates.Client/build.yml)](https://github.com/maurizuki/BIExchangeRates.Client/actions/workflows/build.yml)
[![issues](https://img.shields.io/github/issues/maurizuki/BIExchangeRates.Client)](https://github.com/maurizuki/BIExchangeRates.Client/issues)
[![Nuget](https://img.shields.io/nuget/v/BIExchangeRates.Client)](https://www.nuget.org/packages/BIExchangeRates.Client)
[![Nuget](https://img.shields.io/nuget/dt/BIExchangeRates.Client)](https://www.nuget.org/packages/BIExchangeRates.Client)

A .NET wrapper for the REST API of the currency exchange rates of [Banca d'Italia](https://tassidicambio.bancaditalia.it) (the central bank of Italy).

## Source code

To clone the Git repository containing the source code of BIExchangeRates.Client use the following command:
```
git clone https://github.com/maurizuki/BIExchangeRates.Client.git BIExchangeRates.Client
```

### Solution structure

Project|Description
-------|-----------
BIExchangeRates.Client|Build and pack this project to get the NuGet package to publish
BIExchangeRates.Client.Tests|Unit tests for the ```ExchangeRatesClient``` class methods
BIExchangeRates.Console|A console application that demonstrates how to use the ```ExchangeRatesClient``` class

## Documentation

* [[BIExchangeRates.Client 1.0 API Reference|BIExchangeRates.Client-1.0]]
* [Official REST API documentation](https://tassidicambio.bancaditalia.it/terzevalute-wf-ui-web/assets/files/Operating_Instructions.pdf)
