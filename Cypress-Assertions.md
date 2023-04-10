# Assertions en Cypress

En Cypress, las assertions se utilizan para verificar que ciertas condiciones se cumplan en el código que se está probando. Las assertions son esenciales para escribir pruebas efectivas, ya que permiten verificar que el comportamiento del software es el esperado.

Cypress tiene una amplia gama de assertions integradas, que se pueden utilizar para verificar varios aspectos de la aplicación que se está probando. En esta página, revisaremos algunos de los assertions más comunes que se utilizan en Cypress, junto con ejemplos de cómo se pueden utilizar.


## Assertion .should()
El assertion .should() se utiliza para verificar que un elemento o propiedad de la página tenga un valor específico. Este assertion utiliza una función de callback que devuelve un valor booleano, y si la función devuelve true, el assertion pasa.

**Ejemplo:** `cy.get('button').should('contain', 'Submit');`

Este assertion verifica que un elemento button contenga el texto Submit.


## Assertion .not()
El assertion .not() se utiliza para negar un assertion. Esto significa que el assertion pasará si la condición especificada no se cumple.

**Ejemplo:** `cy.get('button').should('not.be.disabled');`

Este assertion verifica que un elemento button no está deshabilitado.


## Assertion .eq()
El assertion .eq() se utiliza para verificar que un conjunto de elementos coincida con una posición específica en un conjunto.

**Ejemplo:**`cy.get('li').eq(0).should('contain', 'First Item');`

Este assertion verifica que el primer elemento li en una lista contiene el texto "First Item".


## Assertion .contains()
El assertion .contains() se utiliza para verificar que un elemento contenga un texto específico.

**Ejemplo:**`cy.get('h1').contains('Welcome');`

Este assertion verifica que un elemento h1 contiene el texto "Welcome".


## Assertion .should('exist')
El assertion .should('exist') se utiliza para verificar que un elemento existe en la página.

**Ejemplo:**`cy.get('input[type="email"]').should('exist');`

Este assertion verifica que existe un elemento input con el atributo type igual a "email" en la página.


## Assertion .should('not.exist')
El assertion .should('not.exist') se utiliza para verificar que un elemento no existe en la página.

**Ejemplo:**`cy.get('#non-existing-element').should('not.exist');`

Este assertion verifica que no existe ningún elemento con el identificador "non-existing-element" en la página.


## Assertion .should('be.visible')
El assertion .should('be.visible') se utiliza para verificar que un elemento está visible en la página.

**Ejemplo:**`cy.get('#menu').should('be.visible');`

Este assertion verifica que el elemento con el identificador "menu" está visible en la página.


## Assertion .should('not.be.visible')
El assertion .should('not.be.visible') se utiliza para verificar que un elemento no está visible en la página.

**Ejemplo:**`cy.get('.popup').should('not.be.visible');`

Este assertion verifica que el elemento con la clase "popup" no está visible en la página.


## Assertion .should('have.attr')
El assertion .should('have.attr') se utiliza para verificar que un elemento tiene un atributo específico con un valor determinado.

**Ejemplo:**`cy.get('input[name="username"]').should('have.attr', 'placeholder', 'Enter your username');`

Este assertion verifica que un elemento input con el atributo name igual a "username" tiene un atributo placeholder con el valor "Enter your username".


## Assertion .should('have.value')
El assertion .should('have.value') se utiliza para verificar que un elemento de entrada (como un input) tiene un valor específico.

**Ejemplo:**`cy.get('#email-input').should('have.value', 'example@email.com');`

Este assertion verifica que el valor del elemento con el identificador "email-input" es "[example@email.com](mailto:example@email.com)".


## Assertion .should('have.class')
El assertion .should('have.class') se utiliza para verificar que un elemento tenga una clase específica.

**Ejemplo:**`cy.get('button').should('have.class', 'primary');`

Este assertion verifica que un elemento button tiene la clase "primary".


## Assertion .should('have.css')
El assertion .should('have.css') se utiliza para verificar que un elemento tenga un estilo CSS específico.

**Ejemplo:**`cy.get('.button').should('have.css', 'background-color', 'red');`

Este assertion verifica que un elemento con la clase "button" tiene el estilo background-color igual a "red".


## Assertion .should('have.text')
El assertion .should('have.text') se utiliza para verificar que un elemento tenga un texto específico.

**Ejemplo:**`cy.get('h1').should('have.text', 'Welcome to our site!');`

Este assertion verifica que un elemento h1 tiene el texto "Welcome to our site!".


## Assertion .should('match')
El assertion .should('match') se utiliza para verificar que un elemento coincide con una expresión regular.

**Ejemplo:**`cy.get('input[type="text"]').should('match', /^[A-Za-z]+$/);`

Este assertion verifica que el valor de un elemento input de tipo "text" coincide con la expresión regular que solo permite letras mayúsculas y minúsculas.


## Assertion .should('have.length')
El assertion .should('have.length') se utiliza para verificar la cantidad de elementos que se seleccionan.

**Ejemplo:**`cy.get('ul li').should('have.length', 3);`

Este assertion verifica que hay exactamente 3 elementos li dentro de un elemento ul.


## Assertion .should('have.prop')
El assertion .should('have.prop') se utiliza para verificar que un elemento tiene una propiedad específica con un valor determinado.

**Ejemplo:**`cy.get('input[type="checkbox"]').should('have.prop', 'checked', true);`

Este assertion verifica que un elemento input de tipo "checkbox" tiene la propiedad checked con el valor true.


## Assertion .should('be.visible')
El assertion .should('be.visible') se utiliza para verificar que un elemento está visible en la pantalla.

**Ejemplo:**`cy.get('.modal').should('be.visible');`

Este assertion verifica que un elemento con la clase "modal" está visible en la pantalla.


## Assertion .should('be.enabled')
El assertion .should('be.enabled') se utiliza para verificar que un elemento está habilitado para interactuar.

**Ejemplo:**`cy.get('button').should('be.enabled');`

Este assertion verifica que un elemento button está habilitado para interactuar.


## Assertion .should('be.disabled')
El assertion .should('be.disabled') se utiliza para verificar que un elemento está deshabilitado para interactuar.

**Ejemplo:**`cy.get('input[type="submit"]').should('be.disabled');`

Este assertion verifica que un elemento input de tipo "submit" está deshabilitado para interactuar.


## Assertion .should('exist')
El assertion .should('exist') se utiliza para verificar que un elemento existe en el DOM.

**Ejemplo:**`cy.get('#login-form').should('exist');`

Este assertion verifica que un elemento con el identificador "login-form" existe en el DOM.







