# Introduction
This is essentially just a page where I'm going to be detailing all of the steps I'm undertaking to realise this portfolio website.
## App infrastructure setup
### Determining the tech stack
All of my past projects I've made with simple React, HTML, and CSS. After realising more than 5 projects with this very barebones stack, I feel it's time to broaden my horizon a little.
So, for this project I'm going with the following technologies and plugins:
* **Figma** - I'm gonna make a full design in Figma for this website beforehand. I'll be detailing all of the design choices and philosophies here as well.
* **NEXT.JS Framework** - I've only ever made one-pager websites, and I think it's time I figure out multi-page structure. The NEXT.JS built-in router feature seems like the perfect tool to do exactly that.
* **ESLint** - I'm gonna make a point of it to maintain top-level, super neat code bases from now on. ESLint is one of a few plugins that will help me do this. I'll detail the setup for this later on in this document.
* **Prettier** - Again, I want a super clean codebase so a code formatter speaks for itself.
* **Husky** - I was told by a colleague my git commit messages are rather inconsistent, so I'll be studying up on exactly how to do them right, and Husky will assure the messages and commits are good.
* **Tailwind** - Since I find coming up with class names and the use of separate css files to be a real pain in the hooha, I'm going with Tailwind so I can keep every component inside of a single file.
* **Sass** - On top of using Tailwind, I'm gonna use a simple css preprocessor to make my life easier and prevent myself from having to repeat certain sets of classes a bunch of times.
* **Codux** - A little bit of an experimental thing. I'm gonna see if I can't make some of the simpler components in Codux, a React IDE. Maybe it's a more efficient way of making components than coding them out, I don't really know yet.
I feel this tech stack will be a good expansion on my knowledge base. Excited to get to it.
### Setting up the project
I initialized the project using the generic NEXT.JS setup terminal command:
> npx create-next-app@latest 

Then I named it "ys-portfolio", and configured it to my liking:

![Screenshot_1](https://github.com/schouppeyoran/ys-portfolio/assets/107991501/3de9d0d4-66dd-4618-9a44-6a4228dca466)

Now I have a NEXT.JS template app which already accommodates for the use of TypeScript, ESLint, and Tailwind.
The default file structure of the template app looks like this:

![Screenshot_2](https://github.com/schouppeyoran/ys-portfolio/assets/107991501/20442da5-ae0d-4f94-930f-818c7bd04772)

I'm going to go ahead and strip it down a little. I'll make the following changes:
 --- PUT THIS IN LATER I CAN'T BE BOTHERED FIGURING OUT HOW TO STRIP IT DOWN TO ITS TIGHTY WHITIES RIGHT NOW ---

### Setting up ESLint
I was provided with a .eslintrc.json file by create-next-app. I changed its contents to the following:

`
{
  "extends": [
    "next/core-web-vitals",
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:jsx-a11y/recommended",
    "plugin:import/errors",
    "plugin:import/warnings",
    "prettier"
  ],
  "plugins": ["react", "jsx-a11y", "import"],
  "parserOptions": {
    "ecmaVersion": 2021,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "env": {
    "browser": true,
    "node": true,
    "es2021": true
  },
  "rules": {
    // Add your project-specific rules here
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
`


This updated .eslintrc.json configuration extends Next.js, ESLint, React, and Prettier configurations to enforce best practices, consistent code formatting, and accessibility. It sets ECMAScript version to 2021, enables JSX parsing, and supports both browser and Node.js environments. The configuration is adaptable, allowing for additional project-specific rules.

I also installed the VSCode ESLint extension to have the code formatted everytime I save.

### Setting up Prettier
I installed the Prettier - Code formatter extension and then made a ".prettierrc" file in the root directory with the following contents to have the code formatted to industry standards for web development:

`
{
  "semi": false, // Do not use semicolons at the end of statements
  "singleQuote": true, // Use single quotes instead of double quotes
  "printWidth": 80, // Specify the line length that Prettier will wrap code at
  "tabWidth": 2, // Specify the number of spaces per indentation-level
  "trailingComma": "all", // Add a trailing comma wherever possible
  "bracketSpacing": true, // Add spaces inside curly braces
  "jsxBracketSameLine": false, // Put the > of a multi-line JSX element at the end of the last line
  "arrowParens": "avoid", // Omit parentheses around a sole arrow function parameter
  "endOfLine": "auto" // Use the operating system's default line ending
}
`

### Setting up Husky
--- DO THIS LATER ---

### Other Extensions
I also added the following extensions to the VSCode profile:
1. 
