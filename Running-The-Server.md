The server can be run in two modes:
1. Production Mode
2. Development Mode

Settings common to both these running modes can be found in `webpack.common.js`

# Production Mode
To run in production mode, use the following command:
```bash
npm run prod
```
The settings for this running mode can be found in `webpack.prod.js`
This mode features:
- Hot Module Replacement
- Integrated Server with Live Reloading
- Inline Source Maps

The server is hosted on ```localhost:2000```.

# Development Mode
To run in development mode, use the following command:
```bash
npm run dev
```
The settings for this running mode can be found in `webpack.dev.js`
This mode features:
- UglifyJS minimizer
- CSS minimizer and optimizer
- Chunking for JS components
- Chunk hash in filename to optimize caching

The server is hosted by Express from Node.js on ```localhost:2000```.
