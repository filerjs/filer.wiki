# Features

## Streaming file support

Files are stored as single objects in IndexedDB, which doesn't allow efficient read/write for large files (the entire file must be read/written for each data operation).

Files should instead map their data onto extents. This means replacing the `data` attribute on each node with an extent map, allowing the client to read/write the minimal number of extents.

# Enhancements

## Promise API with async/await support

The existing API uses callbacks. Enhance the API to return a promise when no callback is provided.

## ES classes

Convert existing constructors to proper ES classes.
