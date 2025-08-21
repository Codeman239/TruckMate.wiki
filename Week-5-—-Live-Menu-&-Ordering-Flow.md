## Overview
Added live menu UI, cart functionality, and a mock ordering flow. This week’s work establishes the end-to-end ordering wireframe that will later connect to Firestore/Cloud Functions.

## Completed
* MenuScreen with LazyColumn for menu items.
* Add-to-cart and cart state management (in-memory; to be moved to ViewModel/Firestore).
* CartScreen and OrderConfirmationScreen.
* Order flow navigation: Menu → Cart → Checkout → Confirmation.
* Wireframe + sample vendor admin view (to edit menu).

## Files / Paths to Commit
app/src/main/java/com/codyhassey/truckmate/ui/menu/MenuScreen.kt
app/src/main/java/com/codyhassey/truckmate/ui/cart/CartScreen.kt
app/src/main/java/com/codyhassey/truckmate/ui/order/OrderConfirmationScreen.kt
app/src/main/java/com/codyhassey/truckmate/data/MenuRepository.kt   # placeholder/mock data
docs/week5-menu-wireframes.png

## Key Code Snippet (add-to-cart)
// in MenuScreen composable
Button(onClick = { cartViewModel.addItem(menuItem) }) { Text("Add") }

## Test Checklist
*  Add/remove items from cart works.
*  Cart totals calculate correctly (qty * price).
*  Navigation flows to confirmation screen and shows mock order number.
*  Checkout button clears cart and returns to Menu.