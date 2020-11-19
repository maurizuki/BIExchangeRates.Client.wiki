# Constructors

Namespace: [[BIExchangeRates.Client|BIExchangeRates.Client-Namespace]]  
Assembly: BIExchangeRates.Client.dll  
  
Initializes a new instance of the [[ExchangeRatesClient|ExchangeRatesClient-Class]] class.

## Overloads

Overload|Description
-----------|-----------
[[ExchangeRatesClient()\|ExchangeRatesClient-Constructors#exchangeratesclient]]|Initializes a new instance of the ```ExchangeRatesClient``` class using a ```HttpClientHandler``` that is disposed when this instance is disposed.
[[ExchangeRatesClient(HttpMessageHandler)\|ExchangeRatesClient-Constructors#exchangeratesclienthttpmessagehandler]]|Initializes a new instance of the ```ExchangeRatesClient``` class with the specified handler. The handler is disposed when this instance is disposed.
[[ExchangeRatesClient(HttpMessageHandler, Boolean)\|ExchangeRatesClient-Constructors#exchangeratesclienthttpmessagehandler-boolean]]|Initializes a new instance of the ```ExchangeRatesClient``` class with the provided handler, and specifies whether that handler should be disposed when this instance is disposed.

## ExchangeRatesClient()

Initializes a new instance of the ```ExchangeRatesClient``` class using a ```HttpClientHandler``` that is disposed when this instance is disposed.

```c#
public ExchangeRatesClient ();
```

## ExchangeRatesClient(HttpMessageHandler)

Initializes a new instance of the ```ExchangeRatesClient``` class with the specified handler. The handler is disposed when this instance is disposed.

```c#
public ExchangeRatesClient (HttpMessageHandler handler);
```

### Parameters

Parameter|Type|Description
---------|----|-----------
handler|HttpMessageHandler|The ```HttpMessageHandler``` responsible for processing the HTTP response messages.

## ExchangeRatesClient(HttpMessageHandler, Boolean)

Initializes a new instance of the ```ExchangeRatesClient``` class with the provided handler, and specifies whether that handler should be disposed when this instance is disposed.

```c#
public ExchangeRatesClient (HttpMessageHandler handler, bool disposeHandler);
```

### Parameters

Parameter|Type|Description
---------|----|-----------
handler|HttpMessageHandler|The ```HttpMessageHandler``` responsible for processing the HTTP response messages.
disposeHandler|Boolean|```true``` if the inner handler should be disposed of by ```ExchangeRatesClient.Dispose```; ```false``` if you intend to reuse the inner handler.
