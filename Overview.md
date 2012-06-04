## Introduction

Here are some examples from the doctest scripts:

## Finding API

eBay's [Finding API](http://developer.ebay.com/products/finding/) is the newest and preferred API for searching and other functions. 

    >>> f = finding()
    >>> f.execute('findItemsAdvanced', tag('keywords', 'shoes'))        
    >>> if not f.has_error():
    ...     print f.v('itemSearchURL') != ''
    ...     items = f.v('searchResult', 'item') 
    ...     print len(items)
    ...     print f.v('ack')
    ...     print nodeText(f.response_dom().getElementsByTagName('ack')[0])
    ... else:
    ...     print f.error()
    ... 
    True
    100
    Success
    Success
    >>> print "itemId"
    itemId
    >>> print f.v('country', mydict=items[0])
    US
    >>> print f.v('itemId', mydict=items[0])
    270767512869
    >>> print f.v('title', mydict=items[0])
    Womens shoes black cutout Pikolinos 41 11 M peep toe
    >>> print f.v('primaryCategory', 'categoryId', mydict=items[0])
    45333
    >>> 
    >>> # examples using the response dom
    ... titles = f.response_dom().getElementsByTagName('title')
    >>> print titles[0].toxml()
    <title>Womens shoes black cutout Pikolinos 41 11 M peep toe</title>
    >>> print nodeText(titles[0])
    Womens shoes black cutout Pikolinos 41 11 M peep toe
    >>> 
    >>> items = f.response_dom().getElementsByTagName('item')
    >>> 
    >>> # <shippingServiceCost currencyId="USD">4.75</shippingServiceCost>
    ... shipCost = items[0].getElementsByTagName('shippingServiceCost')[0]
    >>> print shipCost.attributes['currencyId'].value
    USD
    >>> print nodeText(shipCost)
    9.5

## Shopping API

The [http://developer.ebay.com/products/shopping/ Shopping API] is a newer API for eBay, designed to be fairly lightweight.

{{{
>>> s = shopping()
>>> s.debug = 5
>>> s.execute('FindProducts', tag('QueryKeywords', 'apple'))
>>> if not s.has_error():
...     print s.v('Ack')
... else:
...     print s.error()
Success
>>> s.execute('FindItemsAdvanced', "%s%s" % (tag('CharityID', '3897'), tag('ModTimeFrom','2010-08-30T19:09:02.768Z' )))
>>> d = s.response_dict()    
}}}

= Trading API =

The [http://developer.ebay.com/products/trading/ Trading API] is the most comprehensive API offered by eBay. It is heavyweight compared to the other available APIs but has many functions that the others do not. The Trading API is needed to implement a full end-to-end buying or selling flow.

{{{
>>> t = trading()
>>> t.execute('GetCharities', tag('CharityID', '3897'))        
>>> if not t.has_error():
...    print nodeText(t.response_dom().getElementsByTagName('Name')[0])
... else:
...    print t.error()
Sunshine Kids Foundation
}}}



= HTML Backend =

The SDK offers an HTML backend allowing one to perform HTTP requests and parse HTML output.

{{{
>>> h = html()
>>> h.execute('http://shop.ebay.com/i.html?rt=nc&_nkw=mytouch+slide&_dmpt=PDA_Accessories&_rss=1')
>>> if not h.has_error():
...     print h.v('rss', 'channel', 'ttl')
...     title = h.response_dom().getElementsByTagName('title')[0]
...     print nodeText( title )
...     print title.toxml()
... else:
...     print h.error()
60
mytouch slide
<title><![CDATA[mytouch slide]]></title>
}}}