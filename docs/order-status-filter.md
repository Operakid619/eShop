# Filter order history by status

`GET /api/orders?status=shipped` returns the signed-in buyer's shipped orders. Matching ignores case and surrounding whitespace. Omitting the parameter or sending a blank value returns the full order history; an unmatched status returns an empty list. The filter is applied after the existing buyer-scoped query, so it cannot expose another buyer's orders.
