# DAX Measures – Sprint 2
Primary Gold model: star schema (fact + dimensions)  
Notes:
- “BF*” measures assume the report/page applies the intended Black Friday date filter context.
- Measures that distinct-count `fact_order_items[order_key]` are designed to avoid double-counting on item grain.

---

## AvgDeliveryDuration
```DAX
AvgDeliveryDuration = 
AVERAGEX(
    FILTER(
        dim_order,
        NOT(ISBLANK(dim_order[order_delivered_customer_date])) &&
        NOT(ISBLANK(dim_order[order_purchase_timestamp])) &&
        VAR Days =
            DATEDIFF(
                dim_order[order_purchase_timestamp],
                dim_order[order_delivered_customer_date],
                DAY
            )
        RETURN Days >= 0 && Days <= 90
    ),
    DATEDIFF(
        dim_order[order_purchase_timestamp],
        dim_order[order_delivered_customer_date],
        DAY
    )
)
```

---

## BFAvgRevenuePerItem
```DAX
BFAvgRevenuePerItem = 
DIVIDE(
    SUM(fact_seller_daily_sales[total_revenue]),
    SUM(fact_seller_daily_sales[total_items_sold]),
    0
)
```

---

## BFAvgRevenuePerOrder
```DAX
BFAvgRevenuePerOrder = 
DIVIDE(
    SUM(fact_seller_daily_sales[total_revenue]),
    SUM(fact_seller_daily_sales[total_orders]),
    0
)
```

---

## BFAvgRevenuePerOrderItem
> Note: This is currently identical to `BFAvgRevenuePerItem` (both divide Total Revenue by Total Items Sold).  
> Keep one and delete/alias the other unless you intend different logic later.
```DAX
BFAvgRevenuePerOrderItem = 
DIVIDE(
    SUM(fact_seller_daily_sales[total_revenue]),
    SUM(fact_seller_daily_sales[total_items_sold]),
    0
)
```

---

## DeliveredOrders
```DAX
DeliveredOrders = 
CALCULATE(
    DISTINCTCOUNT(fact_order_items[order_key]),
    NOT(ISBLANK(fact_order_items[order_delivered_customer_date_key]))
)
```

---

## LateDeliveries
```DAX
LateDeliveries = 
CALCULATE(
    DISTINCTCOUNT(fact_order_items[order_key]),
    NOT(ISBLANK(fact_order_items[order_delivered_customer_date_key])),
    fact_order_items[order_delivered_customer_date_key] > fact_order_items[order_estimated_delivery_date_key]
)
```

---

## OnTimeDeliveries
```DAX
OnTimeDeliveries = 
CALCULATE(
    DISTINCTCOUNT(fact_order_items[order_key]),
    NOT(ISBLANK(fact_order_items[order_delivered_customer_date_key])),
    fact_order_items[order_delivered_customer_date_key] <= fact_order_items[order_estimated_delivery_date_key]
)
```

---

## OnTimeDeliveryPct
```DAX
OnTimeDeliveryPct = 
DIVIDE(
    [OnTimeDeliveries],
    [DeliveredOrders],
    0
)
```

---

## OrdersPerDay
```DAX
OrdersPerDay = 
CALCULATE(
    COUNTROWS(dim_order),
    NOT(ISBLANK(dim_order[order_purchase_timestamp]))
)
```
