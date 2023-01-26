# Summary
Build a simple RESTful cat API using a framework such as [Express](https://expressjs.com/), [CDK](https://aws.amazon.com/cdk/) or [Serverless](https://www.serverless.com/).

# Details
The API should have the following endpoints:

- `GET /breeds`: returns a list of cat breeds in JSON format
- `GET /breeds/:id`: returns the details of a single cat breed in JSON format
- `POST /breeds`: creates a new cat breed
- `PUT /breeds/:id`: updates an existing cat breed
- `DELETE /breeds/:id`: deletes an existing item

The endpoints for creating, updating and deleting cat breeds should be protected with an authentication method of your choice.

The JSON structure of a cat breed should match the following structure:

- id: a unique UUID
- name: breed name, e.g. Ragdoll
- weight: range of weight in metric, e.g. 5 - 9 kg
- temperament: a textual description of the breeds temperament, e.g. Affectionate, Friendly, Gentle, Quiet, Easygoing
- origin: name of the country where the breed originates from
- description: a textual description of the breeds, e.g. Ragdolls love their people, greeting them at the door, following them around the house, and leaping into a lap
- image: a HTTPS link to an image of the cat breed

# Time limit
Spend no more than 3 hours on the app.