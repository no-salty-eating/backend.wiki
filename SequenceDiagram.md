```mermaid
sequenceDiagram 
	participant User
	participant Coupon Module
	participant Order Module
	participant Product Module
	participant Payment Module
	participant Redis Cache
	participant Kafka
	participant Toss
	
User ->> Order Module: Initiate Order
# Order Module ->> Redis Cache: Check Product Stock
# Redis Cache ->> Order Module: Stock Available?

alt Time Sale Product
    Order Module ->> Kafka: Time Sale: Cache Stock Management
    Kafka ->> Product Module: Decrease Redis Stock
    Product Module ->> Redis Cache: Update Stock Set
else General Product
    Order Module ->> Product Module: Feign/WebClient Request
    Product Module ->> Order Module: OK
end

Order Module ->> Coupon Module: Validation Coupon
Order Module ->> Payment Module: Initiate Payment
Payment Module ->> Toss: Send Payment Information

alt Payment Success
		Payment Module ->> Order Module: Send Payment Success Event
else Payemnt Failure
			loop Max Retry Count: 3 
				Payment Module ->> Toss: Retry 
			end
end
Payment Module ->> Order Module: Payment Result Event

alt Payment Success Event
    Order Module ->> Product Module: Decrease Redis Stock
    Order Module ->> Product Module: Update Product DB Stock
    Order Module ->> Coupon Module: Update Coupon Status & Save Usage Record
else Payment Failure Event
    Order Module ->> Redis Cache: Rollback Redis Stock
end


```