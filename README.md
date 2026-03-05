# ReactArt

ReactArt is a simple React application built with Vite. It provides a basic authentication form UI and a styled header component using `styled-components`. The project is meant as a starting point for a community-focused art platform.

## Features

- Responsive header with logo and title
- Email/password input form with validation
- Styled-components used for modular CSS
- Vite development server for fast reloads

## Installation

```bash
# clone the repository
git clone <repo-url>
cd ReactArt

# install dependencies
npm install
```

## Development

```bash
# start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The UI includes a header and authentication inputs.

## Project Structure

```
ReactArt/
├── src/
│   ├── components/
│   │   ├── AuthInputs.jsx
│   │   ├── Button.jsx
│   │   ├── Header.jsx
│   │   ├── Input.jsx
│   │   └── TextButton.jsx
│   ├── assets/
│   │   └── logo.png
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── public/
│   └── ...
├── index.html
├── package.json
└── vite.config.js
```

## Dependencies

- React
- ReactDOM
- styled-components
- Vite

## License

This project is licensed under the MIT License.
