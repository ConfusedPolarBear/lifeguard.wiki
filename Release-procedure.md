0. Commit all code changes and create a new tag with the next semantic version number
1. Run all unit tests
2. Manually verify web interface supports basic operations: logging in, listing all pools, individual pool info and logging out
3. Run ``make clean && make && make archive``. This generates a ``.tar.gz`` archive and should be uploaded to the release page. 