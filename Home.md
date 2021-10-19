## Formulario de la página Checkout
En el formulario se recogen los datos del cliente, dirección de envío y método de pago.
Aunque el envío de los datos se puede hacer a mediante un manejador de eventos al hacer click en el botón es preferible aprovechat el evento `submit` del formulario. 
El botón de envío está en un componente distinto de donde se encuentra el formulario. Para asociar este botón con el formulario que va a desencadenar el evento submit es necesario utilizar un identificador:

`<BaseButton`
    `:type="'submit'"`
    `form="checkoutForm"`
    `class="btn--primary btn--block"`
    `text="Continue & pay"`
 `/>`
