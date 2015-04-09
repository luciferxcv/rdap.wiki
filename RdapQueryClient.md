## Summary
Query ip, domain, nameserver, entity, autnum or help from server.You can also search these objects by parameter.
## Constructor
Declaration | Description
--- | ---
RdapQueryClient(RdapClientConfig config) | Click [here](https://github.com/luciferxcv/rdap/wiki/RdapClientConfig) to view RdapClientConfig.

## Methods
Declaration | Description | Return Type
--- | --- | ---
queryIp(String address) | Query IP by ip address like "74.125.203.113". | IpDto
queryIp(String address, int cidrLength) | Query IP by ip address using CIDR architecture like "222.80.18.18/25". | IpDto
queryDomain(String name) | Query domain by name. | DomainDto
queryNameserver(String name) | Query nameserver by name. | NameserverDto
queryAutnum(long autnum) | Query autnum by Autonomous System Number. | AutnumDto
queryEntity(String handle) | Query entity by handle. | EntityDto
searchDomainByName(String name) | Search domain by name. | DomainDto
searchDomainByNsLdhName(String nsLdhName) | Search domain by nsLdhName. | DomainDto
searchDomainByNsIp(String nsIp) | Search domain by nsLIp. | DomainDto
searchNameserverByName(String name) | Search nameserver by name. | NameserverDto
searchNameserverByIp(String ip) | Search nameserver by ip. | NameserverDto
searchEntityByFn(String name) | Search entity by name. | EntityDto
searchEntityByHandle(String handle) | Search entity by handle. | EntityDto
help() | Query for help. | Help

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