# Examples: layers and features

Pseudocode, not a template. The rule in `SKILL.md` decides, not the names or
file layout used here.

- [Domain defines the interface (L1, L3)](#domain-defines-the-interface-l1-l3)
- [Types stay inside their boundary (L4)](#types-stay-inside-their-boundary-l4)
- [Business calls between features (L6)](#business-calls-between-features-l6)
- [Navigation between features (L6)](#navigation-between-features-l6)

## Domain defines the interface (L1, L3)

Incorrect:

    // domain
    class PlaceOrder(database: SqlDatabase)
        run(order):
            if order.isEmpty(): fail EmptyOrder
            database.execute("INSERT INTO orders ...", order)

Correct:

    // domain
    interface OrderRepository
        save(order: Order)

    class PlaceOrder(orders: OrderRepository)
        run(order):
            if order.isEmpty(): fail EmptyOrder
            orders.save(order)

    // data
    class SqlOrderRepository(database: SqlDatabase) implements OrderRepository
        save(order): database.execute("INSERT INTO orders ...", toRow(order))

**Why:** the rule "no empty orders" should not change when the database does.
Injecting the database is not enough: in the first version, domain still
depends on SQL.

## Types stay inside their boundary (L4)

Incorrect:

    // domain
    interface OrderRepository
        find(id): OrderRow              // database type

    class GetOrderStatus(orders: OrderRepository)
        run(id): Color                  // screen type
            return orders.find(id).status_cd == 3 ? RED : GREEN

Correct:

    // domain
    interface OrderRepository
        find(id): Order

    class Order
        isLate(today): return not delivered and dueDate < today

    // data
    class SqlOrderRepository(database: SqlDatabase) implements OrderRepository
        find(id): return toOrder(database.queryOne("... WHERE id = ?", id))

    // presentation
    color = order.isLate(today) ? RED : GREEN

**Why:** data knows what the column means, domain knows what "late" means, and
presentation knows which colour to show. Each can change alone.

## Business calls between features (L6)

Checkout needs to know whether a customer may order.

Incorrect:

    // checkout, domain
    import customers.data.CustomerTable

    class StartCheckout(customers: CustomerTable)
        run(customerId):
            row = customers.select(customerId)
            if row.blocked == 1 or row.debt > 500: fail NotAllowed

Correct:

    // customers, public domain contract
    interface CustomerEligibility
        mayOrder(customerId): Boolean

    // checkout, domain
    import customers.domain.CustomerEligibility

    class StartCheckout(customers: CustomerEligibility)
        run(customerId):
            if not customers.mayOrder(customerId): fail NotAllowed

**Why:** in the first version, checkout copies a customer rule and depends on
a private table. If either changes, checkout breaks without warning.

## Navigation between features (L6)

Incorrect:

    // checkout, presentation
    import customers.presentation.CustomerEditScreen

    onEditCustomer():
        show(CustomerEditScreen(customerId, CustomerEditController(...)))

Correct:

    // customers, public navigation contract
    interface CustomerNavigation
        openEditor(customerId)

    // checkout, presentation
    onEditCustomer():
        customerNavigation.openEditor(customerId)

**Why:** checkout says where to go, not how the screen is built. A named route
with documented parameters is an equally good contract.
