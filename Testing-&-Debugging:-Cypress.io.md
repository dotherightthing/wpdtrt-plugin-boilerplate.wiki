## Summary

Cypress is used to automate end to end testing.

> End-to-end testing is a methodology used to test whether the flow of an application is performing as designed from start to finish. The purpose of carrying out end-to-end tests is to identify system dependencies and to ensure that the right information is passed between various system components and systems.
> ~ https://www.techopedia.com/definition/7035/end-to-end-test

### Status

* Stable @ 1.6.8
* Needs further documentation and testing re Tenon Accessibility testing via WordPress

***

## Usage

### DOM Assertions

[`chai-jquery`'s](https://github.com/chaijs/chai-jquery) assertions are used with with ~~chai's~~ Cypress's `expect` or [`should`](https://docs.cypress.io/api/commands/should.html) assertions:

* `have.attr`
* `have.class`
* `have.css`
* `have.data`

```
// default viewer attributes
// when element is offscreen
cy.get( '@galleryViewerBelowFold' )
    .should( 'have.class', 'wpdtrt-gallery' )
    .should( 'have.class', 'gallery-viewer' )
    .should( 'have.data', 'has-gallery', 'false' )
    .should( 'have.data', 'expanded', 'false' );
```

