# Summary
Build a simple cat API using a framework of your choice.

# Details
The API should support the following use cases:

- Return a paginated list of cat breeds. The amount of items per page should be configurable by the API consumer, but it should never exceed 50 items.
- Returns the details of a single cat breed, and respond accordingly when the cat breed can not be found.
- Create a new cat breed after validating the input
- Update an existing cat breed after validating the input
- Delete an existing cat breed

The endpoints for creating, updating and deleting cat breeds should be protected with an authentication method of your choice.

The structure of a cat breed should match the following structure:

- id: a unique UUID
- name: breed name, e.g. Ragdoll
- weight: range of weight in metric, e.g. 5 - 9 kg
- temperament: a textual description of the breeds temperament, e.g. Affectionate, Friendly, Gentle, Quiet, Easygoing
- origin: name of the country where the breed originates from
- description: a textual description of the breeds, e.g. Ragdolls love their people, greeting them at the door, following them around the house, and leaping into a lap
- image: a HTTPS link to an image of the cat breed

Use a database of your choice to store the items, and include tests for the endpoints using a testing framework.

Please submit your code along with a written explanation of your choices and approach.

# Time limit
Because time constrains within a project is a daily factor we all struggle with, please don't spent more than 3 hours on your assessment. We just want to get a sense of your thought process and development skills. If there are features you don't have time to implement, Use pseudo code to describe the intended behavior.