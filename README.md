# MAHIM-
350
git@github.com:enayetvai34-lab/MAHIM-.gitworkspaceId: 98996b91-79c2-4bfa-9339-f559615cf0d2
source: android
plugin:
  kotlingen:
    eventClassName: AnalyticsEvent
    generatedEventsPath: app/src/main/java/com/example/pizzadelivery/GeneratedAnalyticsEvents.kt
    documentation: true
    packageName: com.example.pizzadelivery
events:
- id: vJYxYV2tXEZlGh3I9iB_I  # Product Viewed
- id: 5oYkQpzYj-47TPVna3KtH  # Add To Cart Tapped
- id: gEUfBDQlXGAMcOgYzQ98_  # Image Gallery Swiped
- id: 4KYCSy_Dxo9im1342lj-q  # Checkout Started
- id: c0A7K5TETHfyqBmlNgxzX  # Checkout Completed
- id: ReeBFYaGNMjcSAg5AWNZ6  # Payment Method Selected
- id: 7x_C_nhcvdKoJezy8LRfq  # Home Screen Viewed
- id: CxjfQzKJoTblMNS6Dre16  # Home Banner Tapped
- id: V3IyudkmOanyBk_P6r7wd  # Quick Action Tapped
  version: 2// Track a product view
val event = GeneratedAnalyticsEvents.ProductDetails.productViewed(
    productId = "SKU-123",
    productPrice = "29.99"
)
AnalyticsService.track(event)

// Track home screen with entry source enum
val homeEvent = GeneratedAnalyticsEvents.Home.homeScreenViewed(
    activeExperiments = "exp_checkout_v2",
    screenLoadTimeMs = 120.5,
    entrySource = EntrySource.Facebook
)
AnalyticsService.track(homeEvent)

// Track payment method selection
val paymentEvent = GeneratedAnalyticsEvents.Checkout.paymentMethodSelected(
    paymentMetadata = listOf(mapOf("provider" to "stripe")),
    paymentMethod = PaymentMethod.Card,
    supportedMethods = listOf("card", "cash")
)
AnalyticsService.track(paymentEvent)
