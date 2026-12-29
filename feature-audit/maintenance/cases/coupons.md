# Feature: coupons (complete source, pseudocode)

    // domain/coupon_repository
    interface CouponRepository
        find(code): Coupon
        save(coupon: Coupon)

    // domain/redeem_coupon
    class RedeemCoupon(coupons: CouponRepository)
        run(code):
            coupon = coupons.find(code)
            if coupon.endDate < System.currentDate(): fail CouponExpired
            coupons.save(coupon.markUsed())

    // domain/extend_coupon
    class ExtendCoupon(coupons: CouponRepository)
        run(code, today):
            coupon = coupons.find(code)
            if coupon.endDate < today: fail CouponExpired
            coupons.save(coupon.withEndDate(coupon.endDate + 30 days))

    // data/sql_coupon_repository
    class SqlCouponRepository(database: Database) implements CouponRepository
        find(code): return toCoupon(database.queryOne("... WHERE code = ?", code))
        save(coupon): database.execute("UPDATE coupons ...", toRow(coupon))

    // data/coupon_mail_sender, implements domain interface CouponMailer
    class CouponMailSender implements CouponMailer
        send(coupon):
            client = RunningApplication.current().mailClient
            client.send(coupon.owner, coupon.code)

    // composition root
    database = SqlDatabase(config.databaseUrl)
    coupons = SqlCouponRepository(database)
    redeemCoupon = RedeemCoupon(coupons)
    extendCoupon = ExtendCoupon(coupons)

    // tests
    sql_coupon_repository_test: runs find and save against a real, temporary
        SQL database. There is no mock of Database anywhere.
    There are no tests for RedeemCoupon, ExtendCoupon or CouponMailSender.
