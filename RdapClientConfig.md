## Summary
It is used to configure RdapQueryClient or RdapUpdateClient.
## Constructor  
* RdapClientConfig(String url)

  **url :**  _Url of target server._

## Methods
* setConnectTimeout(int connectTimeout)

  **connectTimeout  :** _Milliseconds of connection timeout._
* setReadTimeout(int readTimeout)

  **readTimeout  :** _Milliseconds of read timeout._
* setKeyStoreFilePath(String keyStoreFilePath)

  **keyStoreFilePath  :** _In the case of https, the keystore file might be used. And then, you must designate the keystore file path._
* setKeyStorePassword(String keyStorePassword)

  **keyStorePassword  :** _Password of keystore file._
* setUrl(String url)
  
  **url  :** _If you want to change the url of target server, you can use this method to designate new url._