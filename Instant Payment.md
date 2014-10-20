# Instant Payment

## Setup transaction

Call <code>SetExpressCheckout</code> using this code and let user redirect to the given redirect URI.

```ruby
paypal_options = {
  no_shipping: true, # if you want to disable shipping information
  allow_note: false, # if you want to disable notes
  pay_on_paypal: true #if you want to commit the transaction in paypal instead of your site
}

request = Paypal::Express::Request.new(
  :username   => SET_YOUR_OWN,
  :password   => SET_YOUR_OWN,
  :signature  => SET_YOUR_OWN
)
payment_request = Paypal::Payment::Request.new(
  :currency_code => :JPY,   # if nil, PayPal use USD as default
  :description   => FOO,    # item description
  :quantity      => 1,      # item quantity
  :amount        => 1.00,   # item value
  :custom_fields => {
    CARTBORDERCOLOR: "C00000",
    LOGOIMG: "https://example.com/logo.png"
  }
)
response = request.setup(
  payment_request,
  YOUR_SUCCESS_CALBACK_URL,
  YOUR_CANCEL_CALBACK_URL,
  paypal_options  # Optional
)
response.redirect_uri
```

Assume the end-user approved the payment request on PayPal.com and redirect back to your site.
In the redirect back request, you get <code>token</code> and <code>PayerID</code> in query string.

Remember that if you are in development and you want to use a sandbox account, you must enable sandbox mode in development.rb

```ruby
Paypal.sandbox!
```

## Get Payment details

Call <code>GetExpressCheckoutDetails</code> using this code and ask the user for final approval.

```ruby
response = request.details(token)
# inspect these attributes for more details
response.payer
response.amount
response.ship_to
response.payment_responses
```

## Complete the transaction

Call <code>DoExpressCheckoutPayment</code> using this code.

```ruby
response = request.checkout!(
  token,
  payer_id,
  payment_request
)
# inspect this attribute for more details
response.payment_info
```