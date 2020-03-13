Directory file listing

```
//
//  Todo -- needs to be wrapped to be pulled in
//
exports.getFileList = function(){
  // Modified https://medium.com/stackfame/get-list-of-all-files-in-a-directory-in-node-js-befd31677ec5

  // allow for parameter passing via nodejs kicking off
  var getTargetDir = function (){
    return process.argv[2] ?  __dirname + '/' + process.argv[2] : __dirname + '/'
  }

  //requiring path and fs modules
  const path = require('path');
  const fs = require('fs');

  //joining path of directory 
  const directoryPath = path.join(getTargetDir(), '/');
  // console.log("__dirname: " + directoryPath)

  //passsing directoryPath and callback function
  var file_list;
  fs.readdir(directoryPath, function (err, files) {
      //handling error
      if (err) {
          return console.log('Unable to scan directory: ' + err);
      } 
      //listing all files using forEach
      console.log("Files found ...\n")
      file_list = files.forEach(function (file) {
          // Do whatever you want to do with the file
          console.log(file); 
      });
      console.log('\n');
  });
}
```

