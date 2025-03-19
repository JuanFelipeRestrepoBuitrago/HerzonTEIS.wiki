# Key Features

## *1. Live Auctions*
- *Real-time bidding* with WebSocket
- `OfferRestController.java#placeOffer()` (*line 39*)
- `OfferService.java#placeOffer()` (*line 62*)
- `WebSocketConfig.java`

## *2. Auction Auto Close*
- *Automatically close auction* when time is up
- `AuctionService.java#closeExpiredAuctions()` (*line 111*)

## *3. Advanced Filtering & Search for Jewels*  
- Search jewels by *name, category, and price*  
- JewelService.java#filterJewels() (*line 91*)  
- JewelRepository.java#findFilteredJewels() (*line 46*)  

## *4. Secure User Authentication*  
- *Role-based access control* (Admin & User)  
- *Spring Security* for authentication & authorization  
- UserController.java#registerUser() (*line 47*)