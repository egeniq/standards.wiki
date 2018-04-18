# Summary
Create an Android application written in Kotlin (but Java is also fine) that fetches JSON data from an API endpoint and displays it using a RecyclerView. 

_You may use any 3rd party library_

# Details

Use the following [public API](https://thedogapi.co.uk/documentation.php) to get JSON formatted data:

**URL:** ```(GET) https://api.thedogapi.co.uk/v2/dog.php?limit=100```

**Sample Response:**

```json
{
  "data": [
      {
          "id": "_NTKEP-FNaR",
          "url": "https://i.thedogapi.co.uk/_NTKEP-FNaR.jpg",
          "time": "2017-06-29T03:14:02.391689",
          "format": "jpeg",
          "verified": "1",
          "checked": "1"
      }
      … <more objects>
  ]
}
```

# Features
_Note: Spend no more than an hour per feature._

1. Retrieve and print out the data received from the url above.
2. Parse the data retrieved from the API into a list of objects
3. Display your objects **images** in a RecyclerView, including the **time** value.