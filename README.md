# Pizza-Menu

The goal of this project is to understand components in React. A few simple components are created, styled and conditionally rendered. Additionally props are introduced.

# App

The main component rendered in the root div. It contains the Header-, Menu- and Footer-Component.

## Header

A simple Header that is styled and contains static text.

## Menu

The main content. It iterates over the `pizzaData`-Array and contains Pizza-Compoents corresponding to the items in the array.

### Pizza

Child Component of Menu. It is an `li` containing an image, name, description and price of a pizza. The values are passed to this component through props.
If it is sold out no price is displayed and the style is changed.

## Footer

A simple Footer that displays the opening hours and contains the Order-Component.

### Order

A Child-Component of the Footer that is displayed during the opening hours of the restaurant. It contains some text and a button that has no effect.
