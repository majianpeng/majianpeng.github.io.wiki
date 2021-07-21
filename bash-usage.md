### set -x
debug every command
### debug part script
#!/bin/bash

echo "Hello $USER," 

set -x 

echo "Today is $(date %Y-%m-%d)" 

set +x
