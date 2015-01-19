# GridFS
With GridFS you can store files using an API _similar_ to Mongo's.

### Using GridFS with Redstone Mongo Plugin
To use GridFS you just have to create a new instance, passing it a `Db` reference found in your `dbConn`

```dart
@app.Route("/upload")
newFile(@app.Attr() MongoDb dbConn)
{
    var gridFS = new GridFS (dbConn.innerConn);
    ...
}
```

### Uploading a File
The easiest way to upload a file is through an Html `<form>`, if you don't your page reloading you could use something like this

```html
<form enctype="multipart/form-data" method="POST" action="upload">
    Choose a file to upload: <input name="file" type="file"><br>
    <input type="submit" value="Submit">
</form>
```