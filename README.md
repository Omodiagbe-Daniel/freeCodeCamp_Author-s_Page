# freeCodeCamp Author's Page

## Overview

The Author's Page is a JavaScript project built as part of the freeCodeCamp JavaScript curriculum. It fetches author information from an external JSON API and dynamically displays author profiles on a webpage.

The project includes a pagination feature that allows users to load authors in batches, making it easier to browse through the available profiles.

## Features

- **Dynamic Data Fetching:** Retrieves author information from an external API using the Fetch API.
- **Author Profiles:** Dynamically generates author cards containing the author's name, profile image, biography, and author page link.
- **Pagination:** Displays authors in batches of eight using JavaScript's `slice()` method.
- **Load More Functionality:** Allows users to load additional author profiles without refreshing the page.
- **Biography Preview:** Limits displayed biographies to 50 characters, adding an ellipsis when necessary.
- **Error Handling:** Displays an error message when the API request fails.
- **External Links:** Provides links to individual author pages, which open in new browser tabs.

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Fetch API
- JSON

## JavaScript Concepts Practised

- Fetch API and asynchronous JavaScript
- Promises (`.then()` and `.catch()`)
- Array methods (`forEach()` and `slice()`)
- Object destructuring
- Arrow functions
- Template literals
- Ternary operators
- DOM manipulation
- Event listeners
- Error handling
- Pagination logic

## How It Works

1. The application fetches author information from the freeCodeCamp JSON endpoint.
2. The response is converted into JavaScript objects using `response.json()`.
3. The first eight authors are displayed dynamically.
4. Clicking the **Load More** button retrieves the next batch of eight authors.
5. The Load More button becomes disabled when all available authors have been displayed.
6. If the API request fails, an error message is displayed.

## API Endpoint

The project uses the following JSON endpoint:

`https://cdn.freecodecamp.org/curriculum/news-author-page/authors.json`

## What I Learned

Building this project improved my understanding of asynchronous JavaScript and working with external APIs. I also gained practical experience with array manipulation, destructuring, dynamic HTML generation, and implementing pagination.

It helped me understand how different JavaScript concepts work together to create interactive, data-driven web applications.

## Acknowledgements

- [freeCodeCamp](https://www.freecodecamp.org/) for providing the curriculum and project requirements.

## Author

Developed as part of my frontend development learning journey through freeCodeCamp.
