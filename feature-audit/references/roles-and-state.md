# Examples: roles and state

Pseudocode, not a template. The rule in `SKILL.md` decides, not the names or
file layout used here.

- [What a controller does (R2, R3)](#what-a-controller-does-r2-r3)
- [One reason to change (R1)](#one-reason-to-change-r1)
- [One owner for shared state (S1)](#one-owner-for-shared-state-s1)
- [Form state and saved data (S1)](#form-state-and-saved-data-s1)
- [Calculated values (S2)](#calculated-values-s2)

## What a controller does (R2, R3)

Incorrect:

    class CheckoutController(http: HttpClient)
        onConfirm(cart):
            total = cart.total
            if cart.customer.isMember and total > 100:
                total = total * 0.9
            response = http.post("/orders", { total: total })
            message = response.code == 409 ? "Out of stock" : "Done"

Correct:

    class CheckoutController(placeOrder: PlaceOrder)
        onConfirm(cart):
            loading = true
            result = placeOrder.run(cart)
            loading = false
            message = result is OutOfStock ? "Out of stock" : "Done"

**Why:** the discount is a business rule, and the status code belongs to data.
Loading state and user text are the controller's own work, so they stay.

Also correct, a plain read with no rule in it:

    class OrderListController(orders: OrderRepository)
        onOpen(): items = orders.recent()

**Why:** a use case here would only pass the call on. Do not report it.

## One reason to change (R1)

Incorrect, unrelated jobs together:

    class OrderManager
        calculatePrice(order)
        sendConfirmation(order)
        exportToSpreadsheet(orders)

Also incorrect, one job split up:

    class SubtotalCalculator
    class DiscountCalculator
    class TaxCalculator
    class PriceCalculatorCoordinator    // only calls the other three

Correct:

    class PriceCalculator
        calculate(order): subtotal(order) - discount(order) + tax(order)

**Why:** price, messages and export change for different reasons. The steps
of one price calculation change together, so they belong together.

## One owner for shared state (S1)

Incorrect:

    class ProductController
        cartCount = 0
        onAdd(product):
            cartCount = cartCount + 1
            cartController.cartCount = cartCount

    class CartController
        cartCount = 0

Correct:

    class CartState                     // the one owner
        items (others can only read)
        add(product)

    class ProductController(cart: CartState)
        onAdd(product): cart.add(product)

    class CartController(cart: CartState)
        count: return cart.items.size

**Why:** two copies drift apart as soon as one update is missed. Reading from
the owner, or asking it to change, is always safe.

## Form state and saved data (S1)

Incorrect:

    class ContactController(contacts: ContactRepository)
        onNameTyped(text):
            contacts.cachedContact.name = text      // not saved yet

Correct:

    class ContactController(saveContact: SaveContact)
        draftName                                   // screen state
        onNameTyped(text): draftName = text
        onSave(): saveContact.run(contactId, draftName)

**Why:** until Save, the text belongs to the screen. The first version shows
other screens a name that the user may still cancel.

## Calculated values (S2)

Incorrect:

    add(item):
        items.append(item)
        total = total + item.price      // remove() must remember this too

Correct:

    total: return sum of item.price for each item in items

**Why:** a calculated value cannot go out of step. Store it only when the
calculation is measurably slow, and say what makes the stored value outdated.
