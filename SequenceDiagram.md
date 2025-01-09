```mermaid
sequenceDiagram 
	participant User
	participant Coupon Module
	participant Order Module
	participant Product Module
	participant Payment Module
	participant Redis Cache
	participant Kafka
	participant Toss Payment
	participant PG

User ->> Order Module: Initiate Order
# Order Module ->> Redis Cache: Check Product Stock
# Redis Cache ->> Order Module: Stock Available?

Order Module ->> Kafka: Send Redis Stock Decrease Event
Kafka ->> Product Module: Consume Redis Stock Decrease Event
Product Module ->> Redis Cache: Update Stock Set

Order Module ->> Coupon Module: Validation Coupon
Order Module ->> Payment Module: Initiate Payment
Payment Module ->> Toss Payment: Send Payment Information

alt Payment Success 
		Toss Payment ->> PG: Send Request
		PG ->> Toss Payment: Send Response
		Toss Payment ->> Payment Module: Payment Success
		Payment Module ->> Kafka: Send Payment Result Event
		Kafka ->> Order Module: Consume Send Payment Result Event
else Payemnt Failure
		Toss Payment ->> PG: Send Request
			loop Max Retry Count: 3 
				Toss Payment ->> PG: Retry 
				alt Payment Success
						Toss Payment ->> Payment Module: Payment Success
						Payment Module ->> Kafka: Send Payment Result Event
						Kafka ->> Order Module: Consume Payment Result Event
				else Payment Failure
						Toss Payment ->> Payment Module: Payment Failure
						Payment Module ->> Kafka: Send Payment Result Event
						Kafka ->> Order Module: Consume Payment Result Event
				end
			end
end

alt Payment Result Event : Success
    Order Module ->> Product Module: Decrease Redis Stock
    Order Module ->> Product Module: Update Product DB Stock
    Order Module ->> Coupon Module: Update Coupon Status & Save Usage Record
else Payment Result Event : Failure
    Order Module ->> Redis Cache: Rollback Redis Stock
end


```