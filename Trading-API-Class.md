The eBay Trading API offers secure, authenticated access to private eBay data. Use the eBay Trading API to build applications such as selling and post-sales management applications, manage User information, and initiate the item purchase flow on eBay. 

### Usage
    
    from ebaysdk import trading
    try:    
        api = trading(appid="YOUR_APPID", devid="YOUR_DEVID", certid="YOUR_CERTID", token="YOUR_AUTH_TOKEN")
        api.execute('GetUser', {})
        print api.response_dict()
    except ConnectionError as e:
        raise e

### Usage With YAML
Place a [YAML file](https://github.com/timotheus/ebaysdk-python/wiki/YAML-Configuration/) in your home or /etc/ directory and reference that filename when constructing the object. The default YAML filename is "ebay.yaml". If you use this name it will automatically get picked up.

    from ebaysdk import trading
    api = trading(config_file='myfile.yaml')
    api.execute('GetUser', {})
    print api.response_dict()

### Sandbox Usage

    from ebaysdk import trading
    api = trading(domain='api.sandbox.ebay.com', 
                  appid="YOUR_APPID", devid="YOUR_DEVID", certid="YOUR_CERTID", token="YOUR_AUTH_TOKEN")
    api.execute('GetUser', {})
    print api.response_dict()

### Public Methods

#### trading(**kwargs)

Keyword arguments to trading() constructor

    domain        -- API endpoint (default: api.ebay.com)
    config_file   -- YAML defaults (default: ebay.yaml)
    debug         -- debugging enabled (default: False)
    warnings      -- warnings enabled (default: False)
    errors        -- warnings enabled (default: True)
    uri           -- API endpoint uri (default: /ws/api.dll)
    appid         -- eBay application id
    devid         -- eBay developer id
    certid        -- eBay cert id
    token         -- eBay application/user token
    siteid        -- eBay country site id (default: 0 (US))
    compatibility -- version number (default: 648)
    https         -- execute of https (default: True)
    proxy_host    -- proxy hostname
    proxy_port    -- proxy port number
    timeout       -- HTTP request timeout (default: 20)
    parallel      -- ebaysdk parallel object
    response_encoding -- API encoding (default: XML)
    request_encoding  -- API encoding (default: XML)

#### execute(verb, data)
Execute the HTTP request.

    api.execute('GetUser', {})

#### error()
Returns a string of the HTTP call errors

    if api.error():
        print "has errors: %s" % api.error()

#### response_dom()
Return a DOM object (xml.dom.minidom) of the HTTP response content.

#### response_dict()
Return a dictionary of the HTTP response content.

#### response_content()
Returns the string content from HTTP response call.

#### response_soup()
Returns a BeautifulSoup object of the response

#### response_code()
Returns the HTTP response code.

#### response_status()
Returns the HTTP response status

#### response_codes()
Returns an array of eBay response codes

### API Use Cases

* Unpaid Item Disputes
* Listing Items
* Retrieving the Category Hierarchy for a Site
* Retrieving the Data for One Item
* Retrieving the Order Line Items for a Single Item
* Retrieving the Order Line Items for a Specific Seller
* Retrieving User Information
* Searching for Items
* Working with Seller Events

[see more](https://www.x.com/developers/ebay/products/trading-api)

## More Examples

[see samples](https://github.com/timotheus/ebaysdk-python/tree/master/samples)