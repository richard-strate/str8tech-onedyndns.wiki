# DNS Managment REST API

This page contains deatils about the DNS management REST API provided by [one.com](https://www.one.com).

# Errors

## Invalid/inaccessible domain (any CRUD operation)

`HTTP 403`
````json
{
  "result": null,
  "metadata": {
    "messages": [{
        "text": "No matching order found for current user matching requested domain name",
        "code": "CRMRST_000302",
        "arguments": null,
        "type": "error"
      }]
  }
}
````

## DNS record already exists (Create, Update)

`HTTP 409`
````json
{
  "result": null,
  "metadata": {
    "messages": [{
        "text": "Conflicting DNS record",
        "code": "ECONFLICTINGDNSRECORD",
        "arguments": null,
        "type": "error"
      }]
  }
}
````


## Invalid ID of the DNS record (Update, Delete)

`HTTP 500`
````json
{
  "result": null,
  "metadata": {
    "messages": [{
        "text": "Call to SysApi failed",
        "code": "COMRST_000003",
        "arguments": null,
        "type": "error"
      }]
  }
}
````