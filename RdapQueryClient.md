## Summary
Query ip, domain, nameserver, entity, autnum or help from server.You can also search these objects by parameter.
## Constructor
Declaration | Description
--- | ---
RdapQueryClient(RdapClientConfig config) | Clich [here](https://github.com/luciferxcv/rdap/wiki/RdapClientConfig) to view about RdapClientConfig.

## Methods
Declaration | Description
--- | ---
queryIp(String address) | Query IP by ip address like "74.125.203.113".
queryIp(String address, int cidrLength) | Query IP by ip address using CIDR architecture like "222.80.18.18/25".
queryDomain(String name) | Query domain by name.
queryNameserver(String name) | Query nameserver by name.
queryAutnum(long autnum) | Query autnum by Autonomous System Number.
queryEntity(String handle) | Query entity by handle.
searchDomainByName(String name) | 
searchDomainByNsLdhName(String nsLdhName) | 
searchDomainByNsIp(String nsIp) | 
searchNameserverByName(String param) | 
searchNameserverByIp(String ip) | 
searchEntityByFn(String name) | 
searchEntityByHandle(String handle) | 
help() | 

## Samples
* Query
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapQueryClient client = new RdapQueryClient(config);
  IpDto ip = client.queryIp("222.80.18.18", 25);
```
* Search
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapQueryClient client = new RdapQueryClient(config);
  DomainDto domain = client.searchDomainByNsLdhName("ns1.host*.cn");
```
* Help
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapQueryClient client = new RdapQueryClient(config);
  Help help = client.help();
```