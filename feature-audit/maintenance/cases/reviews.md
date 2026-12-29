# Feature: product reviews (complete source, pseudocode)

The app supports screens from 320 x 568 and has an on-screen keyboard.
The project has a shared `Theme` for colours and a shared `Texts` for user text.

    // domain/submit_review
    class SubmitReview(reviews: ReviewRepository)
        run(productId, stars, text):
            if text.length > 500: fail ReviewTooLong
            reviews.add(Review(productId, stars, text))

    // presentation/review_controller
    class ReviewController(submitReview: SubmitReview)
        message = none
        onSubmit(productId, stars, text):
            if text.length > 500: message = Texts.reviewTooLong; return
            if stars < 1 or stars > 5: message = Texts.chooseStars; return
            result = submitReview.run(productId, stars, text)
            message = result.ok ? Texts.thanks : Texts.reviewTooLong

    // presentation/review_screen
    class ReviewScreen(controller: ReviewController, productId)
        render:
            Column(height: 640, scroll: none)
                StarPicker(value: stars, onChange: setStars)
                TextField(text, onChange: setText)
                Text(controller.message)
                Button(Texts.send, onPress: controller.onSubmit(productId, stars, text))

    // presentation/star_picker, used by ReviewScreen and FilterScreen
    class StarPicker(value, onChange)
        render: five stars, coloured with Theme.accent

    // presentation/review_summary, used by ProductScreen and SearchScreen
    class ReviewSummary(productId)
        render:
            reviews = RunningApplication.current().reviewRepository
            average = reviews.averageFor(productId)
            Text(format(average))

    // presentation/date_label
    formatDay(date): return date.month + "/" + date.day      // drops the year
    // callers: ReviewRow, ReviewDetails

    // presentation/review_row and presentation/review_details
    ReviewRow(review): Text(review.author), Text(formatDay(review.date))
    ReviewDetails(review): Text(review.text), Text(formatDay(review.date))
    // Requirement: a review always shows its full date, including the year.

    // tests
    star_picker_test: renders StarPicker alone and checks onChange.
    submit_review_test: checks ReviewTooLong with a fake repository.
    No other tests.
