Once you have received a response from eBay the object "item" has a number of attributes that can be accessed.

`if int(response.reply.paginationOutput.totalEntries) > 0:
    for i in response.reply.searchResult.item:
        print i.(see any below)`


These can be found with dir(item), but here is a list of some useful ones: 

.condition

.country

.galleryURL

.get

.globalId

.itemId

.listingInfo

.location

.postalCode

.sellingStatus (contains: .convertedCurrentPrice, .currentPrice, .sellingState, .timeLeft) 

.subtitle

.title

.viewItemURL