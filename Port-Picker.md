```
module.exports = function(alternate_port){
  var arguments = getCommandLine();
  var arguments = arguments ? arguments : alternate_port;
  return arguments ? arguments : 8085
}

function getCommandLine(){
  return process.argv[2] 
}
```