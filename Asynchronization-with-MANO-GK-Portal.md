## how does the Network Slice manager know which Network Service has to update?
To keep control of which one of the multiple services belonging to the diferent network slices there might exist, the Network Slice manager uses the "request ID" as a reference.

## Which is the procedure?
when a service instantiation is requested to the Gatekeeper, this generates the request object and answers back with its information like the following json:

     {
       'callback': '',
       'created_at': '2018-09-25T12:56:26.754Z',
       'service': {
            'uuid': '4c7d854f-a0a1-451a-b31d-8447b4fd4fbc',
            'version': '0.2',
            'name': 'ns-squid-haproxy',
            'vendor': 'eu.5gtango'
        },
       'id': '275cc82e-ca8d-4b6e-95cb-02bc9555b195',
       'ingresses': '[]',
       'status': 'NEW',
       'egresses': '[]',
       'request_type': 'CREATE_SERVICE',
       'name': 'NSI_Example_MYNS_1-squid-haProxy-1',
       'updated_at': '2018-09-25T12:56:26.754Z',
       'customer_uuid': None,
       'error': None,
       'instance_uuid': '',
       'blacklist': '[]',
       'sla_id': None
     }

For each Network Service request, the slice-mngr takes the "id" value and keeps it temporarily inside the "servInstanceId" field of each service:
      ...
      "nsr-list": [
       {
         "nsrName": "Service_1",
         "nsrId": "",
         "subnet-nsdId-ref": "4c7d854f-a0a1-451a-b31d-8447b4fd4fbc",
         "subnet-ref": "ns-squid-haproxy",
         "sla-name": "",
         "sla-ref": "",
         "working-status": "INSTANTIATING",
         **"requestId": "275cc82e-ca8d-4b6e-95cb-02bc9555b195"**,
         "vimAccountId:"",
         "isshared": True,
         "isinstantiated": False,
         "vld": [
           {"vld-ref": "mgmt"},
           {"vld-ref": "input"},
           {"vld-ref": "output"}
         ]
       }
      ],
      ...

When the Gk calls (using the POST with the id) the slice-mngr, this will check which slice has a service with this value and updates its ifnormation substituting the "servInstanceId" that had the "id_value" for the "instance_uuid" within the received request information. The previous example would remain as:

      ...
      "netServInstance_Uuid": [
       {
         "servId": "4c7d854f-a0a1-451a-b31d-8447b4fd4fbc",
         "servInstanceId": "instance_uuid",
         "servName": "ns-squid-haproxy",
         "workingStatus": "READY"
       }
      ],
      ...



## GK advices the Slice-mngr a service is READY/ERROR
@app.route(/api/nsilcm/v1/nsi/update_NSIservinstance', methods=['POST'])

## Steps:
1. GK calls the slice-mngr and passes a json
2. Slice-mngr gets the correct NetSlice instantiation from repositories and updates the specific service data.
3. Checks if all services are READY/ERROR, if true updates the NetSlice Instantiation general status to READY/ERROR.
4. Sends to repositories the updated NetSlice instantiation object
5. Returns 201 to GK.
(IDEA)
6. If Gk returns 201, sends information to Portal?¿?

### Two ideas for json design passed when doing POST (one must be choosen):
* The GK gives only the request ID (the slice-mngr will ask for its info and follow the previous process).

       Example:
       {"request_id":"275cc82e-ca8d-4b6e-95cb-02bc9555b195"}

* The GK give the whole request information (the slice-mngr has everything it needs, we avoid one requests to repositories).

       Example:
       {'callback': '', 'created_at': '2018-09-25T12:56:26.754Z', 'service': {'uuid': '4c7d854f-a0a1-451a-b31d-8447b4fd4fbc', 'version': '0.2', 'name': 'ns-squid-haproxy', 'vendor': 'eu.5gtango'}, 'id': '275cc82e-ca8d-4b6e-95cb-02bc9555b195', 'ingresses': '[]', 'status': 'NEW', 'egresses': '[]', 'request_type': 'CREATE_SERVICE', 'name': 'NSI_Example_MYNS_1-squid-haProxy-1', 'updated_at': '2018-09-25T12:56:26.754Z', 'customer_uuid': None, 'error': None, 'instance_uuid': None, 'blacklist': '[]', 'sla_id': None}

