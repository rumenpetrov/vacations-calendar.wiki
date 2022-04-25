## User requirements
* As a visitor, I see header containing logo and navigation to every page
* As a visitor, I see upcoming holiday section on the home page
* As a visitor, I can access a public list of annual holidays per month on a dedicated page

## Product requirements
#### Non-functional requirements
* Google Page speed insights performance score within 90-100(Green) for mobile and desktop
* [Web components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) are used to develop the UI
* [Static Site Generation(SSG)](https://stenciljs.com/docs/static-site-generation) using Stencil will build the application
* Code quality tools are configured
* CI - Automated quality tools runs before merging to main code-base
* CD - Automated build and deploy process

#### Functional requirements - stories
* The application must show header containing logo and navigation to every page
* The application must show upcoming holiday section on the home page by fetching and filtering the data from Google calendar
* The application must show public list of annual holidays per month on a dedicated page by fetching the data from Google calendar