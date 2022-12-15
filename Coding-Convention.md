# Introduction

This document provides guidelines for coding convention and the rules which we must to apply.

- **Style guides**
    
    Javascript style guide
    
    React style guide
    
- **Rules**
- **Tips**
- **Code auto-formatting with Prettier**
    
    <aside>
    💡 Notice: Please do not use indent config settings in `eslint`
    
    </aside>
    
    - Use the code formatting style that is mixed between **[[Airbnb](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript)** style and recommended default **[[Prettier v2.0.2](https://prettier.io/docs/en/options.html)](https://prettier.io/docs/en/options.html)** settings
    - Example **`.prettierrc`** file
    
    ```json
    {
      "printWidth": 100,
      "tabWidth": 2,
      "useTabs": false,
      "semi": true,
      "singleQuote": true,
      "quoteProps": "as-needed",
      "jsxSingleQuote": true,
      "trailingComma": "es5",
      "bracketSpacing": true,
      "jsxBracketSameLine": true,
      "arrowParens": "always",
      "endOfLine": "lf"
    }
    ```
    
    - Need to formatting all available source code in **src** folder? Please execute `npm run format` that is defined with the script in *package.json*
    
    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2234f920-cedc-4127-9467-799702a4db8c/Screenshot_from_2020-04-03_11-36-46.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2234f920-cedc-4127-9467-799702a4db8c/Screenshot_from_2020-04-03_11-36-46.png)
    

---

## Javascript style guide

<aside>
💡 Now we are using [[Airbnb javascript style guide](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript)

</aside>

---

## React style guide

<aside>
💡 Now we are using [[Airbnb react style guide](https://github.com/airbnb/javascript/tree/master/react)](https://github.com/airbnb/javascript/tree/master/react)

</aside>

---

## Rules

- **Check and resolve all warnings message on Console tab of browser when you are developing any features**. If it is not your code, you can ask other team member and resolve it together.
- **Check and resolve all warnings of eslint rules:**
    - Normally, if you code had eslint error, it will make red highlight on your code, please check and resolve it
    - If you still don't see red highlight on your code, please check command line and resolve all warnings
    
- **Don't make your component had more than 300 lines code**, if your component has more HTML section, please create new children stateless component and import into your parent component
- **Must to use Formik and Yup if you want to render Form**, never use redux action to update form field value. Formik and Yup will cover all about the Form
- **Must to use absolute import path instead of relative import path**
    - Example
    
    ```jsx
    // It is absolute import path
    import { USER_CHANGE_PASSWORD_FAIL } from "actions/loginStateActions";
    // It is relative import path
    import { ANY_FIELD_UPDATE, STATE_DETAIL_CHANGE, updatedObject } from "../actions/formActions";
    /* absolute import path will help us can move this file into other folder easier without updating import path*/
    ```
    
- **Use SCSS module to define style for component**
    - References link**:** [https://blog.bitsrc.io/how-to-use-sass-and-css-modules-with-create-react-app-83fa8b805e5e](https://blog.bitsrc.io/how-to-use-sass-and-css-modules-with-create-react-app-83fa8b805e5e)
    - References File Name at: src/views/Login/UserUpdatePassword
    - Example
        
        ```jsx
        // Folder structrue
        - UserUpdatePassword (folder)
         + index.js (file)
         + view.jsx (file)
         + UserUpdatePassword.module.scss (file)
        // At your component, please use
        import classes from './UserUpdatePassword.module.scss'
        // Then use classes at anywhere you want on your component
        // This style will be scoped and it will apply for your component only
        ```
        
- **Folder structure**
    - **Stateful component**
        - index.js (connect redux, define props from action and state of redux store
        - view.jsx (contain component source code)
    - **Stateless component**
        - index.jsx (contain component source code, should not use redux connection for Stateless component)
    - **Reference**: please take a look folder 'src/views/ProductTesting' to have more detail

## Tips

- **Use 'data' and 'func' as props for child component,** we are using hook and function component, so we can map data props and func props from parent component to child component easier
    - Example:
    
    ```jsx
    <ConnectionStatus
    	data={{ classes, supplier }}
    	func={{ formatDate, handleClickOpen }}
    />
    ```
    
- **Try to focus on eslint warning**, it will help you a lot to make your component more clean and easier to map props from parent component to child component
    - Example:
        - I assume i already had HTML block from parent component
        - Then i will create new jsx file and import React from 'react'
        - Then i will define const childCo = props ⇒ { return (); }
        - Then i will pass HTML from parent component into render function of  this component
        - Then i will see a lot of eslint warning when i scroll from top to bottom
        - This warning is undefined props data or props function which childCo is using
        - Then i will focus on it and import or define all of what childCo need to use
        - And it will help you save a lot of times when you split big HTML into child component
- **Try to control state at root (parent) component, it means almost childCo is stateless component**
- **If you would like to use arrow function (function expression) inside React functional component,** make sure you define it first before call it (cause they’re not **hoisted**. Ref is [[here](https://stackoverflow.com/questions/55968738/difference-between-arrow-functions-and-regular-functions-inside-react-functional)](https://stackoverflow.com/questions/55968738/difference-between-arrow-functions-and-regular-functions-inside-react-functional).
- **When do we use Stateless component (only receive props and render HTML + CSS)**
    - **Your component is not defined by any router** - it means you must to access to your component base on one parent component
    - **Your component is reusable component without logic**, just receive props and render
- **When do we use Stateful component (we will connect it with redux)**
    - **When you component is the router defined**, it means you component is one router and we can access to it alone without any related page
    - **When your reuse component has same props data at many places**, and this data will be received from redux store
- **Should have 2 files for your stateful component:** **index.js** (connect redux) and **view.jsx** (render component)