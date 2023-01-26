# Summary
Build a simple RESTful cat API using a framework such as [Express](https://expressjs.com/) or [Serverless](https://www.serverless.com/), but feel free to use another framework of your choice.

# Details
The API should have the following endpoints:

- `GET /breeds`: returns a paginated list of cat breeds in JSON format. The amount of items per page can be provided through a query parameter, but it should never exceed 50 items.
- `GET /breeds/:id`: returns the details of a single cat breed in JSON format or a 404 when the breed can not be found.
- `POST /breeds`: creates a new cat breed after validating the input
- `PUT /breeds/:id`: updates an existing cat breed after validating the input
- `DELETE /breeds/:id`: deletes an existing cat breed

The endpoints for creating, updating and deleting cat breeds should be protected with an authentication method of your choice.

The JSON structure of a cat breed should match the following structure:

- id: a unique UUID
- name: breed name, e.g. Ragdoll
- weight: range of weight in metric, e.g. 5 - 9 kg
- temperament: a textual description of the breeds temperament, e.g. Affectionate, Friendly, Gentle, Quiet, Easygoing
- origin: name of the country where the breed originates from
- description: a textual description of the breeds, e.g. Ragdolls love their people, greeting them at the door, following them around the house, and leaping into a lap
- image: a HTTPS link to an image of the cat breed

Use a specific database such as DynamoDB or MySQL (feel free to use another DB) to store the items, and include tests for the endpoints using a testing framework such as Jest or Mocha.

Please submit your code along with a written explanation of your choices and approach.

# Time limit
Because time constrains within a project is a daily factor we all struggle with, please don't spent more than 3 hours on your assessment. We just want to get a sense of your thought process and development skills. If there are features you don't have time to implement, Use pseudo code to describe the intended behavior.