The running mode of the server is determined by the `NODE_ENV` environment variable.
As per Node.js standards, there are two possible running modes, each with a corresponding value for the `NODE_ENV` variable:
1. Production Mode, when the value is `production`
2. Development Mode, when the value is `development`

This environment variable can be accessed by running scripts through the following:
```javascript 
process.env.NODE_ENV
```
It is not advised to change `NODE_ENV` variable from inside the program as it may cause unexpected behaviour in other scripts running in the program.

# Development Mode
- Verbose Error Messages
- Source Maps for JavaScript Files
# Production Mode
- Faster
- Minified JavaScript Files

More to be added.