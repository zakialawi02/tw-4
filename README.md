# Starterpack Tailwind CSS v4

## Technologies Used

- HTML5
- Tailwind CSS v4
- JavaScript & jQuery
- Font Awesome Icons

## Setup and Development

1. Clone the repository:

   ```bash
   git clone https://github.com/zakialawi02/tw-4.git
   ```

2. Navigate to the project directory:

   ```bash
   cd tw-4
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```
   This will watch for changes in CSS files and automatically rebuild the styles.

## Building for Production

To create a production build with minified CSS:

```bash
npm run build
```

## Deployment

This is a static website that can be deployed to any web server or static hosting service:

1. Build the project using `npm run build`
2. Upload the contents of the `public` directory to your web server
3. Ensure the server is configured to serve `index.html` as the default document

The site requires:

- A web server capable of serving static files
- Internet access for external resources (Font Awesome CDN)
- jQuery
