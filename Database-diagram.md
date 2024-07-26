# Database diagram

using [https://dbdiagram.io/home](dbdiagram)

![Ecommerce (1)](https://github.com/user-attachments/assets/5debbdb9-76e2-46c1-afa3-b4a8085d88ff)

```
Table users {
  user_id uuid [primary key]
  first_name string
  last_name string
  street string
  city string
  country string
  image string
  password string
  salt string
}

Table follows {
  follow_id uuid [primary key]
  shop_id uuid 
  user_id uuid
}

Table cart {
  cart_id uuid [primary key]
  user_id uuid
  product_variations_id uuid
  quantity int
}

Table purchased {
  purchased_id uuid [primary key]
  user_id uuid
  product_variations_id uuid
  status string
  quantity int
}

Table purchase_reviews {
  purchase_reviews_id uuid [primary key]
  product_variations_id uuid
  purchase_id uuid
  description string
  star int
}

Table shops {
  shop_id uuid [primary key]
  user_id uuid
  name string
  description string
}

Table shop_owners {
  shop_owner_id uuid [primary key]
  shop_id uuid
  user_id uuid
}

Table shop_categories {
  shop_categories_id uuid [primary key]
  shop_id uuid
  name string
}

Table products {
  product_id uuid [primary key]
  shop_id uuid
  shop_categories_id uuid
  name string
  description string
}

Table product_images {
  product_images_id uuid [primary key]
  product_variations_id uuid
  url string
}

Table product_variations {
  product_variations_id uuid [primary key]
  product_id uuid
  name string
  quantity int
  price int
}

Ref: users.user_id < follows.user_id
Ref: users.user_id < cart.user_id
Ref: users.user_id < purchased.user_id
Ref: follows.shop_id - shops.shop_id
Ref: cart.product_variations_id - product_variations.product_variations_id
Ref: purchased.product_variations_id - product_variations.product_variations_id
Ref: purchased.purchased_id - purchase_reviews.purchase_id
Ref: purchase_reviews.product_variations_id - product_variations.product_variations_id
Ref: shops.shop_id < shop_categories.shop_id
Ref: shops.shop_id < products.shop_id
Ref: shop_owners.shop_id - shops.shop_id
Ref: shop_owners.user_id - users.user_id
Ref: products.shop_categories_id - shop_categories.shop_categories_id
Ref: products.product_id < product_variations.product_id
Ref: product_variations.product_variations_id - product_images.product_variations_id
```