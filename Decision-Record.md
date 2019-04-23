## create-react-app
Provides a good enough boilerplate that doesn't lock us into any specific solution

## ~css-modules~
~For the current scope we chose to follow the rule of least power compared to css-in-js solutions such as emotion.~

## emotion
* it allows us to integrate pasteup with zero boilerplate
* it allows us to not use any other css pre/post processor to add mixins, functions, fontsets, etc
* if we want to make some bits portable (like the fronts, to allow the fronts tool to preview them) pasteup support is right there already instead of having to provide extra webpack config
* if we wanna pivot from webpack to rollup we aren;t doing anything super webpack specific
