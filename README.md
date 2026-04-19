# Ecommerce Android App

A modern **Ecommerce Mobile Application** built using **Kotlin**, **Jetpack Compose**, and **MVVM Clean Architecture**.  
This app delivers a complete shopping experience with product browsing, cart management, checkout flow, wishlist, and order tracking.

---

# Screenshots

<p align="center">
  <img src="screenshots/login.jpg" alt="" width="18%" />
  <img src="screenshots/home.jpg" alt="" width="18%" />
  <img src="screenshots/best%20sellers.jpg" alt="" width="18%" />
  <img src="screenshots/category.jpg" alt="" width="18%" />
  <img src="screenshots/product%20details.jpg" alt="" width="18%" />
</p>

<p align="center">
  <img src="screenshots/wishlist.jpg" alt="" width="18%" />
  <img src="screenshots/checkout.jpg" alt="" width="18%" />
  <img src="screenshots/place%20order.jpg" alt="" width="18%" />
  <img src="screenshots/orders%20history.jpg" alt="" width="18%" />
  <img src="screenshots/account.jpg" alt="" width="18%" />
</p>

---

# Tech Stack

## Language
- Kotlin

## Architecture
- MVVM + Clean Architecture

## UI
- Jetpack Compose
- Material 3
- Dark Mode Support

## Networking
- Retrofit
- OkHttp
- Kotlin Coroutines

## State Management
- ViewModel
- StateFlow

## Local Storage
- Room Database

## Backend
- Laravel Admin Panel
- Firebase Authentication
- Firestore Database
- Supabase Storage (Images)

## Dependency Injection
- Hilt

## Navigation
- Navigation Compose

## Image Loading
- Coil

---

# Project Structure

```text
app/src/main/java/com/waleed/ecommerce_kotlin/
|- data/
|  |- local/
|  |  |- dao/
|  |  |- entity/
|  |  `- AppDatabase.kt
|  `- repository/
|- di/
|- domain/
|  |- model/
|  |- repository/
|  `- usecase/
`- ui/
   |- components/
   |- navigation/
   |- screens/
   |- theme/
   `- viewmodel/
```

---

# Features

## Product Browsing
- View products in modern grid layout
- Best sellers section
- Categories browsing
- Search products

## Product Details
- Product images
- Price & rating
- Product description
- Add to cart

## Cart System
- Add / Remove items
- Quantity management
- Cart total calculation

## Checkout
- Shipping details
- Order summary
- Place order flow

## Wishlist
- Save favorite products
- Manage wishlist

## Orders
- Orders history
- Order status tracking

