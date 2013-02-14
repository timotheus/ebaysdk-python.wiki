This HTML class can be used to make traditional HTTP/REST calls.
        debug         -- debugging enabled (default: False)
        method        -- GET/POST/PUT (default: GET)
        proxy_host    -- proxy hostname
        proxy_port    -- proxy port number
        timeout       -- HTTP request timeout (default: 20)
        parallel      -- ebaysdk parallel object

##Usage

    from ebaysdk import html
    api = html()
    api.execute('https://github.com/timotheus/ebaysdk-python/wiki.atom')
    print api.response_dict()