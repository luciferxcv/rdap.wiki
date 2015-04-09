## Summary
Query ip, domain, nameserver, entity, autnum or help from server.You can also search these objects by parameter.
## Constructor
Declaration | Description
--- | ---
RdapQueryClient(RdapClientConfig config) | Click [here](https://github.com/luciferxcv/rdap/wiki/RdapClientConfig) to view RdapClientConfig.

## Methods
Declaration | Description
--- | ---
queryIp(String address) | Query IP by ip address like "74.125.203.113".
queryIp(String address, int cidrLength) | Query IP by ip address using CIDR architecture like "222.80.18.18/25".
queryDomain(String name) | Query domain by name.
queryNameserver(String name) | Query nameserver by name.
queryAutnum(long autnum) | Query autnum by Autonomous System Number.
queryEntity(String handle) | Query entity by handle.
searchDomainByName(String name) | Search domain by name.
searchDomainByNsLdhName(String nsLdhName) | Search domain by nsLdhName.
searchDomainByNsIp(String nsIp) | Search domain by nsLIp.
searchNameserverByName(String name) | Search nameserver by name.
searchNameserverByIp(String ip) | Search nameserver by ip.
searchEntityByFn(String name) | Search entity by name.
searchEntityByHandle(String handle) | Search entity by handle.
help() | Query for help.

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