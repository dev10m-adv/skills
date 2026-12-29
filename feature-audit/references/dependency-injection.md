# Examples: dependency injection

Pseudocode, not a template. The rule in `SKILL.md` decides, not the names or
file layout used here.

- [What to inject and what to create (I1)](#what-to-inject-and-what-to-create-i1)
- [Who chooses the implementation (I2, I3)](#who-chooses-the-implementation-i2-i3)

## What to inject and what to create (I1)

Incorrect, creates an external dependency:

    class SendInvoice
        run(invoice):
            mailer = SmtpMailer("mail.example.com")
            mailer.send(invoice.email, InvoiceText().format(invoice))

Also incorrect, injects an internal detail:

    interface InvoiceTextFormatter      // one implementation, no input or output
    class SendInvoice(mailer: Mailer, formatter: InvoiceTextFormatter)

Correct:

    class SendInvoice(mailer: Mailer)
        run(invoice):
            text = InvoiceText().format(invoice)
            mailer.send(invoice.email, text)

**Why:** the mailer reaches outside the app, so a test must be able to replace
it. The formatter only turns values into text. Injecting it adds an interface
and wiring, and gains nothing.

Quick test: does it reach storage, the network, a device or another layer's
implementation? Inject it. Is it a private detail with no input or output?
Creating it is fine.

## Who chooses the implementation (I2, I3)

Incorrect:

    class SendInvoice(container: Container)
        run(invoice):
            mailer = container.get(Mailer)
            mailer.send(...)

Also incorrect, a hidden default:

    class SendInvoice(mailer: Mailer = SmtpMailer())

Correct:

    class SendInvoice(mailer: Mailer)

    // composition root
    mailer = SmtpMailer(config.mailServer)
    sendInvoice = SendInvoice(mailer)
    controller = InvoiceController(sendInvoice)

**Why:** with a container inside the class, nobody can see what it needs, and
a missing dependency fails only when it runs. With a hidden default, the
class still depends on the concrete mailer.
