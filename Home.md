Welcome to the react-cookiebot wiki!

The Cookiebot Consent Banner Loader is a streamlined script designed to effortlessly integrate the Cookiebot consent management platform into your website. This lightweight, GDPR-compliant solution ensures that your site adheres to international privacy regulations by managing and documenting visitor consents for cookies and tracking technologies. Easy to implement and operate, the Cookiebot Loader enhances user trust by providing clear options to accept or reject cookies, maintaining a balance between compliance and user experience.


## Features

* **Easy Integration**: The Cookiebot Consent Banner Loader is a simple script that seamlessly integrates with your website.
* **Cookiebot Cookie Notifikation**: The Cookiebot Consent Banner Loader displays a cookie notification banner to inform users about the use of cookies.


## Installation

To install the Cookiebot Consent Banner Loader, follow these steps: 

Pnpm:
`pnpm add @gietmanic/react-cookiebot`

npm:
`npm i @gietmanic/react-cookiebot`

Yarn:
`yarn add @gietmanic/react-cookiebot`

## Important !!
# **You need to Create a account on [cookiebot.com](https://www.cookiebot.com/) and get your `Cookiebot ID` and `Cookiebot Domain Group ID` to use this package.**

**Only Works on Website registerd at Domains in Cookiebot Pannel**

## Usage/Examples

```javascript
import CookieBotLoader from "@gietmanic/react-cookiebot";

function App() {
  return (
      <html lang="en">
            <body>
                <CookieBotLoader/>
                {children}
            </body>
        </html>

  )
}
```


## Environment Variables

To run this project, you will need to add the following environment variables to your .env file



## Feedback

If you have any feedback, please reach out to us at fake@fake.com


## License

[MIT](https://choosealicense.com/licenses/mit/)
