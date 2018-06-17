The application expects every single database entries to contain specific data. Below is a template for Animal entry. For full example please see [this](../blob/dbfiles/db-files/exampleAnimal.json) file.

```
{
   "_id" : "alpaka",
   "facts" : {
   },
   "images" : [
      {
         "full" : "data:image/jpg;base64,/9j/4AA...",
         "thumbnail" : "data:image/jpg;base64,/9j/4AB..."
      }
   ],
   "text_adult" : [
      "text string"
   ],
   "text_child" : [
      "text string with",
      "<Text style={styles.strong}>formatting</Text>"
   ]
}
```