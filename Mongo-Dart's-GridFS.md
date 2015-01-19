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
The easiest way to upload a file is through an Html `<form>`, if you don't your page reloading you could use the `action` and `submit` combo

```html
<form enctype="multipart/form-data" method="POST" action="upload">
    Choose a file to upload: <input name="file" type="file"><br>
    <input type="submit" value="Submit">
</form>
```
Then you can receive it in Redstone and store it in GridFS
```dart
@app.Route("/upload", methods: const [app.POST], allowMultipartRequest: true)
newFile(@app.Attr() MongoDb dbConn, @app.Body(app.FORM) Map form)
{
    //Get the form input field "file", Redstone decodes uploads to an HttpBodyFileUpload type for you
    HttpBodyFileUpload file = form ['file'];

    var gridFS = new GridFS (dbConn.innerConn);
    
    //Create a GridFS file with 
    var input = new Stream.fromIterable([file.content]);
    var gridIn = gridFS.createFile(input, file.filename);
    
    //Save content type (you'll need this to properly serve the file latter)
    gridIn.contentType = file.contentType.value;
            
    return gridIn.save().then((_) => {'success' : true});
}
```
