# REST API Client

A simple, modern web-based REST API client built with HTML, CSS, and JavaScript. Test your APIs with an intuitive form-based interface.

## Features

- **Multiple HTTP Methods**: Support for GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS
- **Query Parameters**: Easily add and remove query parameters with a dynamic key-value interface
- **Custom Headers**: Add custom request headers as needed
- **Request Body**: Support for request bodies (automatically hidden for GET/HEAD/OPTIONS methods)
- **Beautiful Response Display**: 
  - Separate containers for status code, headers, and body
  - Color-coded status badges (green for 2xx, yellow for 3xx, red for 4xx, purple for 5xx)
  - Formatted JSON responses
  - Clean, readable header display
- **Modern UI**: Gradient design with a responsive layout
- **Real-time Feedback**: Loading states and error handling

## Usage

1. Open `index.html` in your web browser
2. Select the HTTP method from the dropdown
3. Enter the API endpoint URL
4. Add query parameters (if needed)
5. Add custom headers (if needed)
6. Enter the request body (for POST/PUT/PATCH requests)
7. Click "Send Request" to make the API call
8. View the response in the organized sections below

## Response Display

The response is displayed in three separate containers:

1. **Status Code**: Shows the HTTP status code with a color-coded badge and status text
2. **Response Headers**: Lists all response headers in a clean key-value format
3. **Response Body**: Displays the response body with automatic JSON formatting

## Example

### Making a GET Request

1. Select **GET** from the method dropdown
2. Enter URL: `https://api.example.com/users`
3. Add query parameter: `page=1`
4. Click "Send Request"

### Making a POST Request

1. Select **POST** from the method dropdown
2. Enter URL: `https://api.example.com/users`
3. Add header: `Content-Type: application/json`
4. Enter body:
```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```
5. Click "Send Request"

## Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript (async/await)
- Fetch API
- CSS Grid and Flexbox

## CORS Note

Due to browser CORS (Cross-Origin Resource Sharing) policies, some APIs may block requests from this client. If you encounter CORS errors:

- Use a browser extension that disables CORS (for development only)
- Set up a backend proxy server
- Ensure the API server allows requests from your origin

## License

This project is open source and available for personal and commercial use.

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

