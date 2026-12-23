# modbus-socket-io-plc

Modbus + Socket.IO application for monitoring and controlling PLC devices, with a Vue client and an Express/MySQL backend.

## Tech stack
- Backend: Express, Socket.IO, jsmodbus, Sequelize, MySQL
- Auth: bcryptjs + JSON Web Tokens
- Client: Vue client in `client-master/`

## Getting started
```bash
npm install
npm run dev
```

Configure the database connection before running. Models, controllers, routes, and middleware live in their respective folders.
