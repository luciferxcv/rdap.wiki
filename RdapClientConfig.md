## Summary
It is used to configure RdapQueryClient or RdapUpdateClient.
## Constructor  

Declaration | Description
--- | ---
RdapClientConfig(String url) | The parameter **url** is the url of target server

## Methods
Declaration | Description
--- | ---
setConnectTimeout(int connectTimeout) | Setting milliseconds of connection timeout.You can also use default and the value is 3000.
setReadTimeout(int readTimeout) | Setting milliseconds of read timeout.You  can also use default and the value is 10000.
setKeyStoreFilePath(String keyStoreFilePath) | In the case of https, the keystore file might be used. And then, you must designate the keystore file path.
setKeyStorePassword(String keyStorePassword) | Password of keystore file.
setUrl(String url) | If you want to change the url of target server, you can use this method to designate new url.

## Samples

* HTTP:
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapQueryClient client = new RdapQueryClient(config);
    or
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  config.setConnectTimeout(3000);
  config.setReadTimeout(6000);
  RdapQueryClient client = new RdapQueryClient(config);
```
* HTTPS:
```
  RdapClientConfig config = new RdapClientConfig("https://www.sample.com");
  config.setConnectTimeout(5000);
  config.setKeyStoreFilePath("D:/sample.keystore");
  config.setKeyStorePassword("123456");
  RdapQueryClient client = new RdapQueryClient(config);
```