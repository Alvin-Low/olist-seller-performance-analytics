# DAX Measures – Sprint 1
Source table: gold_seller_daily_perf  
Grain: Seller × Day

---

## Total Orders
```DAX
Total Orders =
SUM(gold_seller_daily_perf[total_orders])
```

---

## Delivered Orders
```DAX
Delivered Orders =
CALCULATE(
    [Total Orders],
    NOT(ISBLANK(gold_seller_daily_perf[avg_delivery_days]))
)
```

---

## Late Deliveries
```DAX
Late Deliveries =
CALCULATE(
    [Total Orders],
    gold_seller_daily_perf[has_late_delivery] = 1
)
```

---

## On-Time Deliveries
```DAX
On-Time Deliveries =
CALCULATE(
    [Total Orders],
    gold_seller_daily_perf[has_late_delivery] = 0
)
```

---

## On-Time Delivery Rate
```DAX
On-Time Delivery Rate =
DIVIDE(
    [On-Time Deliveries],
    [Total Orders],
    0
)
```

---

## Avg Delivery Duration
```DAX
Avg Delivery Duration =
AVERAGE(gold_seller_daily_perf[avg_delivery_days])
```

---

## Avg Early Delivery Duration
```DAX
Avg Early Delivery Duration =
CALCULATE(
    [Avg Delivery Duration],
    gold_seller_daily_perf[has_late_delivery] = 0
)
```
