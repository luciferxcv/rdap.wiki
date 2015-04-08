## Summary
It is used to configure RdapQueryClient or RdapUpdateClient.
## Constructor  

Declaration | Description
--- | ---
RdapClientConfig(String url) | The parameter **url** is the url of target server



## Methods
Declaration | Description
--- | ---
setConnectTimeout(int connectTimeout) | Milliseconds of connection timeout
setReadTimeout(int readTimeout) | Milliseconds of read timeout
setKeyStoreFilePath(String keyStoreFilePath) | In the case of https, the keystore file might be used. And then, you must designate the keystore file path.
setKeyStorePassword(String keyStorePassword) | Password of keystore file.
setUrl(String url) | If you want to change the url of target server, you can use this method to designate new url.
