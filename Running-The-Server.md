Running the server is separated into three stages:
1. Build Content
2. Serve Content
3. Watch for Changes and Rebuild Accordingly  

All three of these stages can be run through a single command:
```bash
npm start
```
This command will execute all three stages in order.
# Build Content
During this stage, all of the source files are processed through gulp and transformed into files that will be served to the client. This stage can be run individually through the following command:
```bash
npm run build
```
# Serve Content
During this stage, the server to started and begins serving the content any clients that request it. This stage can be run individually through the following command:
```bash
npm run serve
```
# Watch For Changes
During this stage, all source files are watched. If any changes are applied to them, they will be rebuilt automatically. This stage can be run individually through the following command:
```bash
npm run watch
```