
# Film Manager Service

## Overview

This project implements the REST APIs for the interaction with the Film Manager service, including the selection of the active film of a user.

The Film Manager service also works as a WebSocket server, which informs all the connected clients about the currently logged-in users and their active films.

Moreover, the Film Manager service publishes the status of the film selections (a film can be the active film for at most one user at a time) to an MQTT broker (Eclipse Mosquitto), which forwards it to the subscribed clients.

The project uses an OpenAPI specification (`api/openapi.yaml`) as the blueprint for the REST interface. OpenAPI Generator is used to automatically generate the routing layer that connects the API operations to the application controllers.

## Requirements

The following software is required:

- Node.js 22
- npm
- Java

On the LabInf machines, use `nvm` to install and select the required Node.js version:

```bash
nvm install 22
```

Then install the project dependencies:

```bash
npm ci
```

## Generating the Server Stub

The server routing layer is generated directly from the OpenAPI specification using [OpenAPI Generator](https://openapi-generator.tech/).

Run:

```bash
npm run generate
```

The generated files are placed in the `generated/` folder.

The `generated/` folder must not be edited manually, since its contents are recreated every time the generation command is executed.

Whenever `api/openapi.yaml` is modified, run again:

```bash
npm run generate
```

## Integration

The main parts to complete are:

1. `api/openapi.json` – define the REST API, including paths, operations, parameters, responses, and authentication requirements.
2. `json-schemas/` – define the JSON Schemas used by the API. These schemas can be referenced from the OpenAPI document using `$ref`.
3. `components/` – replace all occurrences of the placeholder `/change/me` with the correct API URLs.
4. `controllers/` – implement the controller logic and connect each operation to the provided services.

The business logic is already provided in the `service/` folder.

Request validation and API routing are automatically handled according to the OpenAPI specification.

### Controller Mapping

The generated routing layer uses the first OpenAPI `tag` and the `operationId` of each operation to determine which controller must handle the request.

For example:

```yaml
tags:
  - ApiFilmsPublic
operationId: getPublicFilms
```

corresponds to the controller file:

```text
controllers/ApiFilmsPublic.js
```

which must export:

```js
module.exports.getPublicFilms = ...
```

Therefore:

```text
first tag    -> controller file name
operationId  -> exported function name
```

Operations sharing the same first tag are handled by the same controller file.

The generated files inside `generated/` may use different internal names and must not be edited manually.

## Running the Server

After generating the routing layer, start the server with:

```bash
npm start
```

The server is available at:

```text
http://localhost:3001
```

Swagger UI can be used to inspect and test the API at:

```text
http://localhost:3001/docs
```

## Testing the App

Use the following credentials for testing:

Username: `user.dsp@polito.it`

Password: `password`

In the `database` folder you can find a [list](database/passwords_databases.txt) of the users with their relative passwords.

## WebSocket Server

The new operation is defined in `api/openapi.json` under the `ApiUsersUserIdSelection` tag:

- `PUT /api/users/{userId}/selection` – select a public film (whose `id` is sent in the request body) as the active film of the user; the user must be a reviewer of the film.

The WebSocket server is implemented in `components/websocket.js` and listens on port `5000`. It is required in `index.js`, so that it is started together with the REST server. The messages are created in `components/ws_message.js` and are compliant with the `ws_message_schema.json` of Lab04; they are sent to all the clients when a user logs in, logs out or selects a new active film.

The React client (`../client`) runs on `http://localhost:5173`, which is the origin allowed by the CORS configuration in `index.js`.

## MQTT

Before starting the server, launch Mosquitto with the configuration file in `../mosquitto-configuration-file` (it enables MQTT over WebSockets on port `8080`):

```bash
mosquitto -v -c mosquitto.conf
```

The MQTT client is implemented in `components/mqtt.js`, which connects to the broker at `ws://127.0.0.1:8080`. It is required in `index.js`, so that it is started together with the REST server. The messages are created in `components/mqtt_message.js` and are compliant with `../MQTT Message schema/mqtt_film_message_schema.json`. Each public film has a topic named with its id, and all the messages are published with the retained flag set to true:

- when the connection with the broker is established, a message is published for each public film (`active` with the id and name of the user who selected it, or `inactive`);
- when a user selects a new active film, an `active` message is published for that film and an `inactive` message for the previously selected film, if any;
- when a public film is created, an `inactive` message is published;
- when a public film is deleted, a `deleted` message is published.

The `PUT /api/users/{userId}/selection` operation now fails with `403` also if the film is already the active film of another user.

## Pagination

To set the number of items per page in API pagination, modify the `ELEMENTS_IN_PAGE` variable in `utils/constants.js`.
