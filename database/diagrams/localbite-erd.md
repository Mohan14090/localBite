erDiagram
    USERS ||--o{ CUSTOMER_ADDRESSES : has
    USERS ||--o{ ORDERS : places
    RESTAURANTS ||--o{ MENU_ITEMS : offers
    RESTAURANTS ||--o{ ORDERS : receives
    FOOD_CATEGORIES ||--o{ MENU_ITEMS : contains
    ORDERS ||--|{ ORDER_ITEMS : includes
    MENU_ITEMS ||--o{ ORDER_ITEMS : selected
    ORDERS ||--o{ PAYMENTS : has
    DELIVERY_PARTNERS ||--o{ DELIVERY_ASSIGNMENTS : receives
    ORDERS ||--o{ DELIVERY_ASSIGNMENTS : assigned
    ORDERS ||--o{ ORDER_STATUS_HISTORY : tracks
    USERS ||--o{ REVIEWS : writes
    RESTAURANTS ||--o{ REVIEWS : receives
