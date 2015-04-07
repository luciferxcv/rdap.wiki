## Summary
Query ip, domain, nameserver, entity, autnum or help from server.Also can search these objects by parameter.
## Constructor

## Methods
* queryIp(String address) 

  **address :** _Ip address._
* queryIp(String address, int cidrLength)

  **address :** _Ip address._
  
  **cidrLength :** _The Integer representing binary number defining the network Bit-Mapped IP address_
* queryDomain(String name)

  **name :** _Domain name._
* queryNameserver(String name)

  **name :** _Nameserver name_
* queryAutnum(long autnum)

  **autnum :** _Autonomous System Number_
* queryEntity(String handle)

Method|Parameter|Sample
--- | --- | ---
RdapQueryClient|config:RdapClientConfig |new RdapQueryClient(config)