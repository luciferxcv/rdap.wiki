## Summary
You can create, update or delete ip, domain, nameserver, entity and autnum by this client.
## Constructor
Declaration | Description
--- | ---
RdapUpdateClient(RdapClientConfig config) | Click [here](https://github.com/luciferxcv/rdap/wiki/RdapClientConfig) to view RdapClientConfig.
## Methods
Declaration | Description | Return Type
--- | --- | ---
create(BaseDto dto) | Create dto object by using this method. | UpdateResponse
update(BaseDto dto) | Update dto object by using this method. | UpdateResponse
deleteIp(String handle) | Delete IpDto object by using this method. | UpdateResponse
deleteDomain(String handle) | Delete DomainDto object by using this method. | UpdateResponse
deleteEntity(String handle) | Delete EntityDto object by using this method. | UpdateResponse
deleteNameserver(String handle) | Delete NameserverDto object by using this method. | UpdateResponse
deleteAutnum(String handle) | Delete AutnumDto object by using this method. | UpdateResponse
## Samples
* Create
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapUpdateClient client = new RdapUpdateClient(config);
  IpDto ip = new IpDto();
  ip.setHandle("ip-handle-1");
  UpdateResponse response = client.create(ip);
```
* Update
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapUpdateClient client = new RdapUpdateClient(config);
  IpDto ip = new IpDto();
  ip.setHandle("ip-handle-1");
  ip.setCountry("cn");
  UpdateResponse response = client.update(ip);
```
* Delete
```
  RdapClientConfig config = new RdapClientConfig("http://www.sample.com");
  RdapUpdateClient client = new RdapUpdateClient(config);
  UpdateResponse response = client.deleteIp("ip-handle-1");
```