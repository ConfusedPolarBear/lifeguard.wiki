1. Commit all code changes and run all unit tests
2. Manually verify web interface supports basic operations
   1. Logging in / logging out
   2. Displaying all pools
   3. Displaying an individual pool's status
1. Create a new tag with the next semantic version number
1. Run ``make clean && make && make archive``. This generates a ``.tar.gz`` archive and should be uploaded to the release page. 