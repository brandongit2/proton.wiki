The running mode of the server is determined by the `NODE_ENV` environment variable.
As per Node.js standards, there are two possible running modes, each with a corresponding value for the `NODE_ENV` variable:
1. Production Mode, when the value is `production`
2. Development Mode, when the value is `development`

This environment variable can be accessed by running scripts through the following:
```javascript 
process.env.NODE_ENV
```
It is not advised to change `NODE_ENV` variable from inside the program as it may cause unexpected behaviour in other scripts running in the program.

By default, if the value of `NODE_ENV` is undefined, it will be set to `development`.

# How To Select a Mode
There are multiple ways to set the `NODE_ENV` variable.
## Setting the Environment Variable
For Linux-based OS:
```bash
export NODE_ENV=production
```
or 
```bash
export NODE_ENV=development
```
For Windows:
```batch
SET NODE_ENV=production
```
or
```batch
SET NODE_ENV=development
```
## Inline with Command
```bash
NODE_ENV=production npm start
```
or
```bash
NODE_ENV=development npm start
```

# Development Mode
- Verbose Error Messages
- Source Maps for JavaScript Files
# Production Mode
- Faster
- Minified JavaScript Files

More to be added.