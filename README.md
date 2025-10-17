# Markdown to HTML Renderer

This is a single-file, responsive web application that converts a Markdown file (`input.md`) into HTML and renders it directly in the browser. It leverages Tailwind CSS for styling and the `marked` library for markdown parsing.

## Features

*   **Markdown to HTML Conversion:** Automatically fetches `input.md` and converts its content to HTML.
*   **Responsive Design:** Styled with Tailwind CSS for optimal viewing on various screen sizes.
*   **Single-File Application:** All necessary HTML, CSS, and JavaScript are contained within `index.html` for easy deployment.
*   **Automatic Styling:** Includes custom CSS to style the rendered markdown output for enhanced readability, mimicking the aesthetics of Tailwind's `@tailwindcss/typography` plugin.

## How to Use

1.  **Save the Files:** Ensure `index.html` and `input.md` (and any image attachments like `sample.png` if referenced in `input.md`) are in the *same directory*.
2.  **Open in Browser:** Simply open `index.html` in your web browser.

The application will automatically fetch `input.md`, convert its content, and display it.

## Project Structure

```
.
├── index.html       # The main application file
├── input.md         # The markdown file to be rendered
└── LICENSE          # Project license (MIT)
```

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **Tailwind CSS:** For utility-first styling and responsive design. (Used via CDN with custom inline styles for markdown rendering).
*   **JavaScript:** For fetching the markdown file and handling its conversion.
*   **Marked.js:** A markdown parser and compiler written in JavaScript.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.