Add the follow code in your template `cart.liquid` in the section when you add the terms and conditions:

```
<!-- more add the ToS prefer-->
      <div class="checkout-agreement">
        <input id="cart-agreement" type="checkbox" name="agreement">Acepto la <a href="/pages/{{ settings.cart-agreement-page }}">Política de Cambios y Devoluciones</a>
      </div>
<!-- more add the ToS preferent-->
```

In your `theme.js.liquid` inner `$(document).ready(function() {....`

```
function checkAgreement() {
  	var value = $('#cart-agreement')[0].checked;
    if (value) {
      $('#checkout').prop('disabled', false);
      //$('#paypal-express-button').prop('disabled', false);
    } else {
      $('#checkout').prop('disabled', true);
      //$('#paypal-express-button').prop('disabled', true);
    }
  };
  if ($('#cart-agreement').length) {
    checkAgreement();
    $('#cart-agreement').change(checkAgreement);
  }
```


In your custom-css file add the follow code
```
#checkout:disabled, #paypal-express-button:disabled {
    background: #d8d8d8 !important;
    cursor: not-allowed;
}
```